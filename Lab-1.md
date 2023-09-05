In Lab 1 we were assigned to set up our firewall and workstation virtual machines. Both VMs had their operating systems installed and just needed to be configured. For our firewalls we are using pfSense community addition an open source operating system for routers and firewalls based on FreeBSD. The workstation runs Windows 10. 

In order to finish this lab I had to do the following steps:
1. [[ Connect the firewall to both my LAN and the WAN in vSphere| vSphere##Assigning Network Interfaces]] 
2. [[ Power on the firewall | vSphere#Powering a Virtual Machine On and Off]]
3. [[ Assign the LAN and WAN interfaces in pfSense | pfSense##Assigning interfaces]]
4. [[ Assign IP addresses for both interfaces and an upstream gateway in pfSense | pfSense##Assigning IP Addresses]]
5. [[ Connect the Windows 10 workstation to the LAN in vSphere | vSphere##Assigning Network Interfaces]]
6. [[ Power on the Windows 10 VM | vSphere#Powering a Virtual Machine On and Off]]
7. [[ Change the host-name on the Windows 10 system to include my name | Windows 10##Changing The Hostname]]
8. [[ Set up a new local administrator account on the Windows 10 system | Windows 10##Adding a New Local Administrator]]
9. [[ Assign an IP address and default gateway on the Windows 10 system | Windows 10##Assigning an IP Address and Default Gateway]]
10. [[ Use the pfSense web GUI to finish setting up the firewall through the Windows 10 system | pfSense#GUI]]