In this lab we were tasked with configuring a Linux server with a host name, network settings, and one new user. This server will be used as a DHCP server in the future. I decided to do the first few steps in a different order for added security. Here is what we had to do:
1. [[Power on the DHCP server.|vSphere#Powering a Virtual Machine On and Off]]
2. [[Log in as the root user.|Linux]]
3. Use the [[nmtui|Linux##Network and Host Name Configuration]] utility to change the network settings and host name.
4. [[Create a new named user.|Linux##Users and Groups]]
5. [[Add that named user to the wheel group to give them sudo access.|Linux##Users and Groups]] 
6. [[SSH into the server from a Windows 10 workstation as the named user. |Linux##SSH]]
7. [[Demonstrate a few commands through that shell. |Linux#Basic Commands]]