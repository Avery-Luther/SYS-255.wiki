# \*UNDER CONSTRUCTION\*
Linux is an open-source operating system kernel developed by Linus Torvalds in 1991. The title Linux has since expanded to cover a verity of operating systems that use it as their kernel known as distributions. In this class we are using the distribution CentOS, a branch of Red Hat, as a DHCP server.
#Access
##Local
After powering on the machine, use your desired credentials to log into the system. When typing your password you will notice that the characters you are typing are not appearing on the screen. Your keyboard is not broken, that is done just to hide your password.
##SSH
SSH stands for Secure SHell and is used to access Linux systems remotely through a command line. In these labs you will use your Windows 10 workstation to access the DHCP server via SSH. Open a command prompt and enter "ssh USERNAME@IPADDRESS" but use the username of the user that you would like to access on the Linux system and the IP address of the Linux system. If successful you will be prompted for a password. When typing your password you will notice that the characters you are typing are not appearing on the screen. Your keyboard is not broken, that is done just to hide your password.
# Configuration
## Network and Host Name Configuration
Once logged in, run the command "nmtui" as root. From here on use the arrow keys and enter to navigate the menus. Select Edit a connection the the interface that you want to edit. Under IPv4 select manual then click show. Under Addresses click add then enter you IP address with the subnet mask like so:"xxx.xxx.xxx.xxx/xx". Select gateway and DNS server in the same way and enter the IP addresses without the subnet mask. Select Search domains then enter your domain name (in my case that would be avery.local). When done click OK then back. Once you are at the home screen for the utility, click Activate a connection, then select your interface. Once you are back at the home screen click Set hostname. Enter your desired hostname (for these labs it is dhcp01-avery) then select OK. After you are done configuring your settings click OK then log out and back in again. All of your network settings should be updated.
## Users and Groups 
# Basic Commands
## sudo
Sudo will run the command that follows it as the root user. It can also be used to elevate to the root user with the -i flag. 
## ip
## man
## cd
## chmod
## 