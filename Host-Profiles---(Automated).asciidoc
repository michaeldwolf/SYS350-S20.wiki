The attached script demonstrates how you can automate bulk addition of stateless ESXi hosts via Auto Deploy with static IP addresses using Host Profile Answer files, as long as you know the primary boot MAC address, or BIOS UUID of the new hosts ahead of time.  The following excerpt from the script describes how this works (refer to the script for more details):

This is an interesting approach for host profile automation to deploy bulk static IP.


***


# vSphere 5.0 PowerCLI Auto Deploy script for pre-determined static IP
#
# Daniel Hiltgen - 9/12/11
#
#
# There are two common ways to set up hosts with static IP addresses using Auto
# Deploy.  The preferred mechanism is to enter static entries within your DHCP
# server so it always hands out the same IP address to a given MAC address.
# Then ESX is configured to use DHCP, but will always get the same IP.  This
# script does not address that approach.  Please refer to your DHCP server
# documentation for more details on setting this up.
#
# The alternative approach is to set up host profiles to use a static IP
# address and have an answer file for each host that defines its addresses.
# Normally on first boot, the host will stay in maintenance mode, and require
# the admin to manually re-apply the profile, at which point you would enter
# the IP addresses in the GUI which are then stored in the answer file.  This
# script demonstrates how you can "pre-answer" the static IP settings for hosts
# so that no user intervention is required on first boot.  The script
# is structured to facilitate bulk addition of new servers.  As long as you
# know the MAC address of the primary boot NIC, or the BIOS UUID, then you
# can run this script to set up all the IP addresses 
#
# To use this script, first you must set up a host profile with the static
# IP addresses.  First configure a host with the desired static networks
# (e.g., management, vmotion, FT, etc.), then extract a host profile from
# that host, then go into the host profile editor, and update the IPv4
# address settings.
#
# Within the Host Profile Editor, this is defined in
# 
#   (Your Profile Name)
#      Networking configuration 
#         Host Port Group 
#            [portgroup name]*
#               IP address settings
#                  IPv4 address
#                     --> User specified IPv4 address to be used while applying the configuration <--
#
# [*] - Replace this string with the applicable port group name(s)
#
# Pre-condition:
#  * You must have the host profile attached to the cluster (or parent folder)
#    where you intend to place the hosts prior to running the script
#  * The host profile uses a user specified IPv4 address for the vmknic
#    network(s)
#
# 
# This script assumes you have only these types of user specified properties. If you
# create a profile with other user specified properties, you'll need to modify
# the logic below to update each of those for the new host(s), or they will
# still remain in maintenance mode after first boot until you manually enter
# the extra information.
#
# This script takes as input a CSV file with the new hosts to set up, with the
# following format:
#
#  Primary_MAC_address,Image_Profile,Cluster_name
#    [,Port_Group_Name,IPv4_address,IPv4_netmask] (one or more of these blocks)
#
#

# If you want to change the script to identify systems by BIOS UUID instead
# of MAC address, change the following to "uuid" and the first column of the
# data file will be the UUID string
$IDType="mac"
#$IDType="uuid"



# Hashtable so we don't look up duplicate objects multiple times
$targetClusters=@{}
$imageProfiles=@{}
function processCSV
{ param($file)
   Get-Content $file | foreach {
      $hostNetworks=@()
      $line = $_.split(",")
      $targetID=$line[0] # MAC or UUID
      $imageProfileName=$line[1]
      $targetClusterName=$line[2]
      for ($offset = 3;$offset -lt $line.length-1; $offset += 3) {
         # [ [portgroup,ip,netmask]+ ]
         $hostNetworks += , ($line[$offset], $line[$offset+1], $line[$offset+2])
      }
   
   
      $targetIP=$hostNetworks[0][1]
      $targetNetmask=$line[2]
   
      # Fetch the cluster
      if ($targetClusters -notcontains $targetClusterName) {
         $targetCluster = Get-Cluster $targetClusterName
         $targetClusters[$targetClusterName] = $targetCluster
      } else {
         $targetCluster = $targetClusters[$targetClusterName]
      }
      if (-not $targetCluster) {
         throw ("Could not locate target cluster: " + $targetClusterName)
      }
      $clusterView = $targetCluster | Get-View

      # Fetch the image profile
      if ($imageProfiles -notcontains $imageProfileName) {
         $imageProfile = Get-EsxImageProfile $imageProfileName 
         $imageProfiles[$imageProfileName] = $imageProfile
      } else {
         $imageProfile = $imageProfiles[$imageProfileName] 
      }
      if (-not $imageProfile) {
         throw ("Unable to located image profile: "+$imageProfileName+"`r`nDid you forget to run Add-EsxSoftwareDepot to the depot that contains this image profile before launching this script?")
      }

      # Check for existence of the host already
      $currentEAP = $ErrorActionPreference
      $ErrorActionPreference = "silentlycontinue"
      $targetHost = Get-VMHost $targetIP
      $ErrorActionPreference = $currentEAP
      if(-not $targetHost) {
         # It's new, so add the host
         # NOTE: This protects against running the script multiple times, but
         #       if the host had booted DHCP it might be added under a different
         #       hostname.  To be exhaustive, we could scan the inventory for
         #       hosts that have the expected MAC address so we don't leave
         #       cruft lying around, but I'll leave that as an exercise for
         #       the reader.
         $connectSpec = New-Object VMware.Vim.HostConnectSpec

         # See if we can resolve the hostname
         $targetHostname = $null
         $currentEAP = $ErrorActionPreference
         $ErrorActionPreference = "silentlycontinue"
         $targetHostname = [System.Net.Dns]::gethostentry($targetIP)
         $ErrorActionPreference = $currentEAP
         if (-not $targetHostname) {
            $connectSpec.HostName = $targetIP
         } else {
            $connectSpec.HostName = $targetHostname.HostName
         }
         $connectSpec.UserName = "root"
         $connectSpec.Password = "" #Unused... we're adding disconnected
         $targetHost = $clusterView.AddHost($connectSpec, $false, $null, $null) | Get-VIObjectByVIView
      }
      if (-not $targetHost) {
         Write "Unable to add $targetIP"
      } else {
         # wire up Auto-Deploy to associate the ID to this system
         Set-DeployMachineIdentity -VMHost $targetHost -Identifier ($IDType + "=" + $targetID) |Out-null

         # Set the image profile
         # If you have an image profile rule that captures the host this
         # is technically unnecssary
         Apply-EsxImageProfile -ImageProfile $imageProfile -Entities $targetHost

         # Check to see if it already has an answer file
         $answerFile = $hostProfileManagerView.RetrieveAnswerFile($targetHost.ExtensionData.MoRef)
         if (-not $answerFile) {
            # Create an answer file with the IP addresses filled in
            $answerFileCreateSpec = New-Object VMware.Vim.AnswerFileOptionsCreateSpec
            foreach ($network in $hostNetworks) {
               $addr = New-Object VMware.Vim.KeyAnyValue
               $addr.key = "address"
               $addr.value = $network[1]
               $mask = New-Object VMware.Vim.KeyAnyValue
               $mask.key = "subnetmask"
               $mask.value = $network[2]
               $propPath = New-Object VMware.Vim.ProfilePropertyPath
               # Fix up the portgroup name (comma becomes underscore, squash spaces)
               $propPath.ProfilePath = 'network.hostPortGroup["key-vim-profile-host-HostPortgroupProfile-'+$network[0].Replace(",","_").Replace(" ","")+'"].ipConfig'
               $propPath.PolicyId = "IpAddressPolicy"
               $param = New-Object VMware.Vim.ProfileDeferredPolicyOptionParameter
               $param.InputPath = $propPath
               $param.Parameter += $addr
               $param.Parameter += $mask
               $answerFileCreateSpec.UserInput += $param
            }

            # Now store the new answer file information
            $hostProfileManagerView.UpdateAnswerFile($targetHost.ExtensionData.MoRef, $answerFileCreateSpec)

            Write "Added Host $targetHost"
         } else {
            Write "Host $targetHost already has a valid answer file, skipping."
         }
      }
   }
}



if ($args.Length -lt 1) {
   Write "Arguments: <csv_file>"
   Write "   Format of csv file is... "
   Write "   "$IDType",Image_Profile,Cluster_name,Port_group_name,IPv4_address,IPv4_netmask,..."
   Write "   where the port group, ipv4 addr and netmask repeat one or more times"
   Write "   For example, a host with two vmknics might look like this:"
   Write "00:50:56:9c:59:38,MyProfile,MyCluster,Management Network,192.168.1.10,255.255.255.0,vmotion,192.168.2.10,255.255.255.0"
   exit
}

if (-not $DefaultVIServer) {
   write "You aren't connected to VC - please run Connect-VIServer before launching this script"
   exit
}

$hostProfileManagerView = Get-View "HostProfileManager"

processCSV $args[0]

