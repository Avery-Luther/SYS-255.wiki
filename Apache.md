Apache is a web server application that in these labs, runs under a Linux box named web01.

# Installation
Install the httpd package using the [[yum package manager | Linux#installing-software]]. After that [[change the firewall|Linux#firewall]] rules to allow http and https or ports 80 and 443. Once completed test the functionality by navigating to the server's domain name or IP address in a web-browser. You should see a page that looks like this:
![apacheDemo](https://github.com/Avery-Luther/SYS-255/assets/113251295/fb18f78e-8444-455e-be3d-fe6a1abe52f6)

# Changing the webpage
To upload your own web page to the server, delete the welcome.conf file in the /etc/httpd directory. Then go to the /var/www/http directory and paste any html file in there. Rename it to index.html and it will display as your homepage.
