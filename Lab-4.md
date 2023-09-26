In this lab, we turned our CentOS virtual machine into a DHCP server. To do this we had to do the following things:
* [[SSH into the Linux virtual machine from wks01|Linux##SSH]]
* [[Install the DHCP service using the yum package manager|Linux##Installing Software]]
* Use [[Vim]] to modify the [[DHCP|DHCP#Server Configuration]] configuration file to include my default gateway, subnet mask, domain name, DNS server, and the range of IP addresses the server should assign.
* [[Start the DHCP deamon.|Linux#Deamons]]
* [[Set the deamon to run on boot|Linux#Deamons]]
* [[Configure the server's firewall to allow incoming DHCP traffic|Linux#Firewall]]
* [[Configure WKS01 to use DHCP to automatically configure its IPv4 settings.|Windows 10#Assigning an IP Address and Default Gateway]]
* [[Modify the DHCP configuration file to change the default and maximum lease time|DHCP]]
* [[Restart the DHCPD deamon|Linux#Deamons]]
* [[Renew the lease on wks01|Windows 10##Renewing a DHCP lease]]

For deliverable 5 we were asked to look into three different items related to DHCP. I looked into three different DHCP messages that we haven't discussed yet which can be found on the [[DHCP]] page.