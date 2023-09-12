In this lab we connected and configured our own Microsoft Active Directory Domain server. From here on out we will use this server to manage our network's domain. In order to configure the server and existing workstation, we had to do the following:
1. [[Connect the AD server to the LAN network in vSphere|vSphere#Adding A Network Interface]]
2. [[Power on the AD server|vSphere#Powering A Virtual Machine On and Off]]
3. [[Assign an IP address, subnet mask, default gateway, and DNS server|Windows Server 2019##Configuring IP Addresses]]
4. [[Assign a hostname to the server|Windows Server 2019##Changing The Hostname]]
4. [[Assign the server the Active Directory Domain Server role|Windows Server 2019##Assigning The Active Directory Domain Server Role]] and [[promote the server to a Domain Controller|Windows Server 2019##Promoting To A Domain Controller]]
5. [[Add forward and reverse DNS records for all other systems on the network| Windows Server 2019##Adding a DNS Record]]
6. [[Make new domain administrator and unprivileged user accounts|Windows Server 2019##Creating New Users]]
7. [[Join the existing workstation to the domain|Windows 10##Joining an Active Directory Domain]]