PfSense is an open-source operating system for firewalls and routers based on free BSD. We use this operating system in our labs on the firewall Virtual Machine.

# CLI
The command line interface is used for the initial configuration of the firewall. Once the Windows 10 system is on the network the web GUI can be used for further configuration.

## Assigning Interfaces
Before continuing, make sure that you know both the MAC addresses of the interfaces that you want to configure and the networks that they are connected to. When presented with a list of options labeled 0 through 16, select 1 then press enter. Do not configure the VLANs. Set the WAN interface to the interface that is connected to the WAN, and the LAN interface to the interface that is connected to the LAN. When you are prompted to confirm your choices do so.

## Assigning IP Addresses
When presented with a list of options labeled 0 through 16, select 2 then press enter. Select the interface that you want to assign an IP address to then press enter. If you are using DHCP, configure it now. Enter your IP address then press enter. Enter the IP address's subnet mask with the CIDR number. If this is a WAN interface, enter your upstream gateway. If it is a LAN interface skip this because the firewall is the gateway for the LAN. When prompted about using HTTP for the GUI, enter no. 

# GUI
The GUI is where the bulk of the configuration takes place for pfSense systems. 

## Accessing The GUI
Access it through a browser on a system that is on the same LAN as the firewall using the IP address for the firewall's LAN adapter. When the browser inevitably freaks out due to a lack of certification, ignore the warning and proceed. The default credentials are username: admin password: pfsense.

## System Wizard
The system Wizard is what opens on first logging into the GUI. It will display all of the commonly changed settings when first configuring a firewall. The important ones to change are your hostname, domain, DNS server, [[RFC1918]], and root password.

# Sources
Learn About the pfSense Project. https://www.pfsense.org/about-pfsense/. Accessed 5 Sept. 2023.
