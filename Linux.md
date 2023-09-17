Linux is an open-source operating system kernel developed by Linus Torvalds in 1991. The title Linux has since expanded to cover a variety of operating systems that use it as their kernel known as distributions. In this class, we are using the distribution CentOS, a branch of Red Hat, as a DHCP server.
# Access
## Local
After powering the machine on, use your desired credentials to log into the system. When typing your password you will notice that the characters you are typing are not appearing on the screen. Your keyboard is not broken, that is done just to hide your password.
## SSH
SSH stands for Secure SHell and is used to securely access Linux systems remotely through a command line. In these labs, you will use your Windows 10 workstation to access the DHCP server via SSH. Open a command prompt and enter "ssh USERNAME@IPADDRESS" but use the username of the user that you would like to access on the Linux system and the IP address of the Linux system. If successful you will be prompted for a password. When typing your password you will notice that the characters you are typing are not appearing on the screen. Your keyboard is not broken, that is done just to hide your password.
# Configuration
## Network and Host Name Configuration
Once logged in, run the command "nmtui" as root. From here on use the arrow keys and enter to navigate the menus. Select Edit a connection the the interface that you want to edit. Under IPv4 select manual then click show. Under Addresses click add then enter your IP address with the subnet mask like so: "xxx.xxx.xxx.xxx/xx". Select gateway and DNS server in the same way and enter the IP addresses without the subnet mask. Select Search domains then enter your domain name (in my case that would be avery.local). When done click OK then back. Once you are at the home screen for the utility, click Activate a connection, then select your interface. Once you are back at the home screen click Set hostname. Enter your desired hostname (for these labs it is dhcp01-avery) then select OK. After you are done configuring your settings click OK then log out and back in again. All of your network settings should be updated.
## Users and Groups 
To add a new user, use the useradd command as root like so "useradd USERNAME". To change its password, use the passwd command like so "passwd USERNAME". To give it permission to use sudo, add it to the wheel group with this command "usermod -aG wheel USERNAME". 
# Basic Commands
## sudo
Sudo will run the command that follows it as the root user. It can also be used to temporarily elevate you to the root user with the -i flag. 
## ip
The ip command is used to view and change your network settings. A few common things that you can use it for are bringing interfaces up and down (ip link set INTERFACE up/down), view your IP address (ip address), or view your routing table (ip route).
## man
The man command or the manual command, is a sort of universal help command. If you use it before almost any command, it will show you its manual page. Manual pages include a description of the command, how to use the command, and examples of how it may be used. One thing that I learned about the man command is that it can also be used to view general Linux help as well. One example of this is "man heir" which will explain the basic Linux file hierarchy.
## cd
The cd command does not burn CDs, it changes directories. Simply type cd then the directory that you want to go to and it will take you there. if you use a / before the directory it will be relative to the root directory. If you don't include a / then it will be relative to the directory that you are currently in. Additionally, if you type a .. it will bring you back one directory.
## chmod
The chmod command is used to modify file permissions. Say you write a bash script to automate changing your MAC address. You need to give that script the permissions to execute before you can execute it. Chmod can do that. To do that you would use the command "sudo chmod +rwx macchanger.sh". The rwx means read write execute.
## nano
The utility nano is used to edit text files. To use it simply type "nano" followed by the file name. 