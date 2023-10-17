In lab six I got a new VM to play with! Its role on my network is to be a file server so it will be named FS01. This server is different than the other servers because it runs [[Windows Server Core]], a stripped down version of windows designed to be super light weight. To get the server up and running with file services I had to do the following:
1. Cable FS01 in vSphere and power it on.
2. Change the admin password at boot when prompted.
3. Change the hostname, configure the network settings, then domain join FS01.
4. Install File Service Resource Management Tools on AD02 (had to rebuild AD01 due to a bad case assessment nuke script)
5. Create 2 new users (Alice and Bob) and add Alice to a new global security group (Sales-Users)
6. Using the freshly installed remote management tools, I had to install the File Server and File Server Resource Manager roles on FS01 from AD02
7. Change the firewall rules on FS01 to allow for remote file service management
8. Create a new share on FS01 from AD02
9. Give the new Sales-Users group full control while removing everyone else from the share.
10. Link the share to a drive letter with a GPO