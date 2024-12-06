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

![image](https://github.com/user-attachments/assets/1054f2d9-f244-4415-bdd6-f6f031a269c7)
***
## HAProxy VM Setup
On the HAProxy VM, obtain an IP address using ```dhclient```.

Then verify that the two Apache servers can be pinged before continuing.
***
# Configuration of Load Balancing on HAProxy VM
## Frontend Configuration
For this lab, the IP address of the HAProxy VM will be the Virtual IP (VIP).

Edit **haproxy.cfg** in the **/etc/haproxy** directory to include the following.

![image](https://github.com/user-attachments/assets/984fe0cb-4d3e-49d8-a2f6-68354897e0da)

These three lines of text will create a VIP for a server pool call **web-srv-pool-1**, have the pool use the HAProxy VM's IP address and port 80, and define the group name for the backend servers, respectively.
***
## Backend Configuration
For the backend configuration, enter the following.

![image](https://github.com/user-attachments/assets/cd13b53d-c9da-4442-8acc-5c828a8f9f81)

These four lines of text will create the backend group, use the RoundRobin method for load balancing, and specify the names and IP addresses on port 80 associated with the two Apache servers, respectively.

Save the file and restart HAProxy. Make sure that it is running.

```
systemctl restart haproxy
systemctl status haproxy
```
***
## Testing the Connection
In a browser, browse to the IP address of the HAProxy VM. It should switch between the pages for both Apache servers when refreshing the page.

![image](https://github.com/user-attachments/assets/b0cba81d-6c36-41c5-ab8d-9b2bdf835495)

![image](https://github.com/user-attachments/assets/1ce93d81-c88d-413d-a51d-a9770028dc49)
***
# Enable HAProxy Logging
## Configuring rsyslog
Next, we configured **rsyslog** to log HAProxy info to **/var/log/haproxy.log**.

Edit **/etc/rsyslog.conf** to look like the following.  

![image](https://github.com/user-attachments/assets/6734066b-8df5-455c-bb8f-a610f21b21a8)

![image](https://github.com/user-attachments/assets/be1d0e7d-c9a9-490e-beb3-930085235a55)

Save the file and restart the service.

```systemctl restart rsyslog```
***
## Testing the Connection
Refresh the browser with the IP address of the HAProxy VM in the search bar. Then run the command ```tail -f /var/log/haproxy.log``` on the HAProxy VM. Access to the site should be logged and show RoundRobin connection attempts.

![image](https://github.com/user-attachments/assets/b4e4a067-8ac7-4b3c-bab4-260c4c2fd777)
***
# Configuration of Health Checks
## Enabling Health Checks for the Backend Servers
Then, health checks were enabled for the backend servers.

Edit the **haproxy.cfg** file and add the word **check** after the server definitions.

![image](https://github.com/user-attachments/assets/2aec218f-acf7-4590-9a6d-3ceaa13b3d5a)

Save the file and restart HAProxy.
***
## Testing Health Checks for Down Servers
Rerun the ```tail -f /var/log/haproxy.log``` command and shut down Server 2. The log should show a "server2 is DOWN" message. Only Server 1's page should show up when connecting to the frontend server in the browser.

Now restart Server 2 remembering to reobtain an IP address and start Apache. The log should now show a "server 2 is UP" message.

![image](https://github.com/user-attachments/assets/f00a8f72-2a6b-42bd-94be-8ba3dfaf032a)

Doing the same process but with Apache on Server 2 should yield similar results.
***
# Additional HAProxy Configurations
## Changing the Apache Server Ports from 80 to 8008
Navigate to **/etc/httpd/conf/httpd.conf** on Server 1 and 2 and change the listening port to 8008.

![image](https://github.com/user-attachments/assets/e913c1a7-95aa-412a-a7d3-f48e914a9c86)

On the HAProxy VM, edit the **haproxy.cfg** file and change the port numbers like so.

![image](https://github.com/user-attachments/assets/7941d4db-0226-4a31-a5dd-b9e4a242836d)

Then update the firewall on the Apache servers to allow port 8008.

![image](https://github.com/user-attachments/assets/0ea21a4a-60c8-4151-a2d8-f339ca2f7265)

Remember to apply the changes to the firewall on both Apache servers and restart it.

```firewall-cmd --reload```

In a browser, navigate to the Apache servers and specify port 8008 in the search. The page should load successfully for both servers.

![image](https://github.com/user-attachments/assets/fbf0d2b1-ebb1-4f5a-9f6b-4558b8af2f4a)

![image](https://github.com/user-attachments/assets/ab5f79f7-4778-410f-a2dc-fb3705ba009e)
***
## Updating the HTTP Checks to Look for a Specific URL
Lastly, we updated the HTTP checks to look for a specific URL, in this case **index.html**.

The backend configuration in **haproxy.cfg** was edited like so.

![image](https://github.com/user-attachments/assets/21063fb4-6254-4e34-a24f-fbe45693c128)

The last line will tell HAProxy to use a HEAD request for **index.html** and send it using the HTTP/1.1 protocol. The ```host:localhost``` header is included since virtual hosts are being used with Apache.

When done, save the file and restart HAProxy. Then rerun the command ```tail -f /var/log/haproxy.log``` and rename the **index.html** files on both Apache servers.

Example: ```mv index.html check.html```

If done correctly, a Layer 7 Down message should show up for both servers in the log. Changing the names of the HTML files back to **index.html** should restore the status of the Apache servers and show a Layer 7 Up message for them in the log.

![image](https://github.com/user-attachments/assets/de4ddfd9-afae-400b-b5b0-57c3350741fa)