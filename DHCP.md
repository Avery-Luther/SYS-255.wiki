DHCP stands for Dynamic Host Configuration protocol. It is used to configure various network settings on hosts that request to do so. In these labs we are running a CentOS server as a DHCP server. 
# Messages
* Discover - A broadcast to the whole network by a host that needs an IP address and other network configurations.
* Offer - The DHCP sends a broadcast back to the network offering an IP address after it recives a Discover message. 
* Request - The host responds with another broadcast asking to assign the IP address offered. 
* ACK - An acknowledgment by the server again, broadcasted, giving the client permission to use that IP. There will also be other configuration information givin in this message
* Release - Sent when a client wants to end its IP lease early.
* Decline - Sent when a client thinks that the IP that the server offered is invalid or different than preferred. 
* Inform - Sent when a client already has a manually configured IP address, but wants other information like a DNS server provided by a DHCP server.

# Configuration
All of the DHCP configurations that we need to change for these labs are found in the /etc/dhcp/dhcpd.conf file. Use a text editor like [[Vim]] to modify it. If you want to learn more about how the config file works, run the man command on it.
## Comments
All lines starting with a \# are a comment and will be ignored by the program.
## Main configuration file
When typing anything into a configuration file make sure that you are 100% sure that you typed everything correctly before writing to the file. I forgot to double check everything twice during lab 4 and it costed me a lot of time troubleshooting. A few mistakes that I made were misspellings and forgetting to close the brackets at the end of the file. Here is what the file should look like when done with the configuration. <br>
![image](https://github.com/Avery-Luther/SYS-255/assets/113251295/ffa47d31-c2f2-4418-94d9-5dc9eba41d37)
