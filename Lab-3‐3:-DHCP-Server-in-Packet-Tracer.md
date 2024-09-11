# Purpose
In this lab, we used Cisco Packet Tracer to configure a DHCP server that will assign IP information to laptops and workstations in a network.
***
# Configuring the DHCP Server
To start, we enabled and configured DHCP on the distribution-layer server (Services > DHCP > Service On). Then we changed the last octet of the Start IP Address to 100.

![image](https://github.com/user-attachments/assets/bf536788-5c94-4fc4-822b-788e07a23d1c)

Pools for each VLAN from Lab 2-1 were created and added to the DHCP server.

![image](https://github.com/user-attachments/assets/ba31175a-37a2-4073-ab02-903993d6f3e2)

Then, we added a workstation and connected it to FastEthernet0/4 of East-Core-Switch-01 and made sure this port was an access port on VLAN 1. The workstation should be able to request and receive an IP address from the DHCP server by going to Desktop > IP Configuration > DHCP in the workstation's settings. Similarly, you can run the command ```ipconfig /renew``` from the command line to perform the same action.

![image](https://github.com/user-attachments/assets/64e18118-039c-4925-aa69-0b5e7685e32b)
***
# Configuring DHCP Relay
