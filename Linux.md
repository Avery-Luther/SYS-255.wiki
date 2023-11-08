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
## Windows Domain Joining
SURPRISE!!! It's 2023 and you can now join Linux boxes to Active Directory Domains! To do this we use a tool called realmd. To install it install the realmd package along with samba, samba-common, oddjob, oddjob-mkhomedir, and sssd. Once installed use the "realm join --user=%domain-user@domain-name% domain-name" command as root to join it. You can then use the command "realm list" to see all of the realms (Realm is Linux for domain) that you are a part of. After joining the box to the domain you can log into the box as a domain user.

# Basic Commands
## sudo
Sudo will run the command that follows it as the root user. It can also be used to temporarily elevate you to the root user with the -i flag. 
## ip
The ip command is used to view and change your network settings. A few common things that you can use it for are bringing interfaces up and down (ip link set INTERFACE up/down), view your IP address (ip address), or view your routing table (ip route).
## man
The man command or the manual command, is a sort of universal help command. If you use it before almost any command, it will show you its manual page. Manual pages include a description of the command, how to use the command, and examples of how it may be used. One thing that I learned about the man command is that it can also be used to view general Linux help as well. One example of this is "man heir" which will explain the basic Linux file hierarchy. You can also use this command to find help pages for configuration files. An example of this would be "man dhcpd.conf" which would give you information about the DHCP configuration file. 
## cd
The cd command does not burn CDs, it changes directories. Simply type cd then the directory that you want to go to and it will take you there. if you use a / before the directory it will be relative to the root directory. If you don't include a / then it will be relative to the directory that you are currently in. Additionally, if you type a .. it will bring you back one directory.
## chmod
The chmod command is used to modify file permissions. Say you write a bash script to automate changing your MAC address. You need to give that script the permissions to execute before you can execute it. Chmod can do that. To do that you would use the command "sudo chmod +rwx macchanger.sh". The rwx means read write execute.
## nano
The utility nano is used to edit text files. To use it simply type "nano" followed by the file name. 
## cp
The cp command copies files from one directory to another. Type the command then the file you want to copy followed by the directory you wish to copy it too. If you need to copy a directory with multiple sub-directories, use the -r flag to specify recursion. 

# Managing Software
To manage software on linux, unlike Windows systems, you use what is known as a package manager. A package manager installs, manages, and uninstalls software packages. In these labs we will be using the yum package manager which is the default on CentOS systems. Other package managers include apt and pacman.
## Installing software 
To install a package using yum, simply run the command "yum install %package name%" and when asked to confirm select y. Its that easy. The package manager will go find the package and install it on your system in a matter of seconds. 

# Deamons
A deamon is a system service that runs in the background on a Linux system. On CentOS, deamons are controlled using the systemctl command.
## Starting Deamons
To start a deamon use the command "systemctl start %deamon name%" as root. For example, you could start the dhcpd deamon with the command "sudo systemctl start dhcpd". 
## Configuring Deamons to Run at Boot
Oftentimes you want a deamon to start at boot so you don't have to start all of your server's services manually. To do this, simply run the command "systemctl enable %deamon name%" as root. For example, in lab 4 I ran "sudo systemctl enable dhcpd" to automatically start the DHCP service at startup.
## Restarting a Deamon
Sometimes in order for changes to a service's configuration to take effect, the service has to restart. To do this run the command "systemctl restart %service name%" as root. 

# Firewall
The CentOS has a built in firewall just like Windows does but sometimes it can get in the way. In our environment we need to allow DHCP traffic through the firewall. 
## Allowing a Service
Run the command "firewall-cmd --add-service=%service name% --permanent" as root then run "firewall-cmd --reload" as root. Example: http or https to open ports 80 or 443. This will allow all of the traffic for that particular service through the firewall. The --permanent flag will keep the changes even after a reboot. We reload the firewall after the configuration change to allow the changes to take place.
## Listing All Firewall Rules
Simply run the command "firewall-cmd --list-all" as root.

# Permissions
File and directory permissions are an important part of cybersecurity. They can help ensure all three parts of the CIA Triad. They work in a similar way to Windows file permissions but are a little bit different. Each file and directory has 3 sets of permissions. The user perms, the group perms, and the overall perms. All of these can be changed viewed using the ls -l command for all of the files in a directory or an ls -ld for the current directory's  permissions. To change the permissions you use the chmod command followed by "%option code% %+ or -% % r and/or w and/or x%" as root or the file's owner. Using the u option code will change the owner's permissions, using the g option code will change the group's permissions, and using the o option code will change the permissions for everyone else. Using a - will remove permissions and using a + will add permissions. Using r will change the read permissions, using w will change the write permissions, and using x will change the execute permissions. To change the group associated with the file, use the command "chgrp %group name%". 