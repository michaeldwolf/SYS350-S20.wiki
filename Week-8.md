This guide will show how to update Vcenter to a new version using two methods



Vcenter 
A. First you are going to need to go to the vSphere remote admin page after you login
B. Next you navigate to upgrades on the left menu
C. Pick the newest update package and then select it to install it

ESXI - Server
A. SSH in the appliance as root
B. Enter " esxcli software profile update -p" the version that you want to update to "-d" 
the URL to get it
OR
esxcli software profile update -p ESXi-6.7.0-8169922-standard -d /vmfs/volumes/<your datastore>/VMware-ESXi-6.7.0-8169922-depot.zip


Alternative method
For this method you need to obtain a copy of the latest 6.7 update as an ISO file so that you can mount it 

A.  Mount the ISO as a disk drive
B.  SSH into vCenter as root - other users do not have the right perms
C.  `"software-packages install --iso --acceptEulas"`
D.   "shutdown reboot -r updating"

ESXI
A.  Depending on the version of ESXI you can take a USB drive and add the installer as an ISO and run it as a bootable device