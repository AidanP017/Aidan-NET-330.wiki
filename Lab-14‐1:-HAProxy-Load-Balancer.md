# Purpose
In this lab, we used the open-source software HAProxy to set up web-server load-balancing using an HAProxy and two Apache virtual machines.
***
# Lab Setup
## Obtaining IP Addresses
On the two Apache virtual machines, we ran the command ```dhclient``` to obtain IP addresses.

Verify that both virtual machines are able to ping each other before moving on.
***
## Enable Apache
On both Apache virtual machines, create a text file called **index.html** in the **/var/www/html** directory that includes the name and number of the respective servers.

```
cd /var/www/html
touch index.html
vi index.html
Aidan-Server 1 (on Server 1)
Aidan-Server 2 (on Server 2)
```

Then, start the Apache servers using the command ```systemctl start httpd``` and verify that both servers can be reached in a browser before proceeding.

![image](https://github.com/user-attachments/assets/6cae36c1-cfbc-4fb6-a7ff-154c7bea24e2)
***
## HAProxy VM Setup
On the HAProxy VM, obtain an IP address using ```dhclient```.

Then verify that the two Apache servers can be pinged before continuing.
***
