Windows 10 is Microsoft's last generation operating system. It is still commonly used on most networks as it is still supported by Microsoft and Windows 11 is relatively new. We are using Windows 10 on the Workstation system in the Labs.

# Configuration

## Changing The Hostname
First, open the file explorer. Right click This PC then click Properties. Click Change Settings then click the change button that is right next to To Rename This Computer. Enter your new hostname. Once complete restart your system.

## Adding a New Local Administrator
Press the Windows key then type lusrmgr.msc then hit enter. select the Users folder on the left. Right click a blank spot in the center of the window then click New User. Enter a username, password, and description, then change any additional settings with the checkboxes. To make the user an administrator, right click it in the lusrmgr.msc window the click properties. In the new window, click Member Of then Add. In the text box enter HOSTNAME\Administrator where HOSTNAME is your system's hostname. 

## Assigning an IP Address and Default Gateway 
Press the Windows Key then search for Network and Sharing Center. Once there click Change Adapter Settings. Right click the adapter that you want to change the IP address of, then click properties. Double click Internet Protocol Version 4. Check the Use The Following IP Addresses circle then Enter your IP address, subnet mask, default gateway, and DNS server. If you are using DHCP leave all of the configurations set to automatic.

## Renewing a DHCP lease
Open Powershell and run "ipconfig /release" then run "ipconfig /renew". If successful you will see update lease times, and possibly different IP configurations.

## Joining an Active Directory Domain
As an Administrator, open the file explorer, right click this PC then click properties. Under Computer name, domain, and workgroup settings, click change settings. Now, click change than select the Domain Check box and enter the domain name you wish to join. You will be prompted for administrator credentials, use an Active Directory Domain Admin account. DO NOT USE A LOCAL ADMIN ACCOUNT BECAUSE IT WILL NOT WORK. Restart the computer and your system is not a part of the domain.
## Testing Functionality
Open a new PowerShell window and use the following commands to test various changes to your system.
* whoami - Used to check what user you are logged in as.
* hostname - Will show the host name of the system.
* ping \*IP ADDRESS\* - Used to test if you and a different system can communicate over the network.
* ipconfig - Will show your network configurations. Use /all to see more information like your MAC address.
* nslookup - Used to test DNS records.
* gpupdate - Will update group policy settings with the /force option.
* gpresult - Used to show group policy membership.