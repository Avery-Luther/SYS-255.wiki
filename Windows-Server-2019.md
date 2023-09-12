# \*UNDER CONSTRUCTION\*
Windows Server 2019 is Microsoft's last-gen server operating system. In our labs, we will be using it to control DNS and Active Directory. 

# Networking
## Configuring IP Addresses
After logging into the system as an administrator, launch the Server manager app in the start menu. Click Local Server, then in the properties menu, click on the current IP address of the interface that you want to configure. If you haven't configured an IP address yet or are using DHCP, click on IPv4 address assigned by DHCP. In the new window, right click the interface that you want to configure, then click Properties. Double click on Internet Protocol Version 4 (TCP/IPv4). In the last window, assign your IP address, subnet mask, and default gateway. If the server is currently being used as a Active Directory Domain server, use the preferred DNS server of 127.0.0.1 (Your local address). If you are in the process of setting up your Active Direcory Domain server, use your preferred DNS as your Preferred DNS (in these labs use 10.0.5.2 or the pfSense Firewall).

# Active Directory

# DNS
## Adding a Reverse Lookup Zone

## Adding a DNS Record
