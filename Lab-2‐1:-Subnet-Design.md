# Purpose
In this lab, we used Cisco Packet Tracer to build and design a school network.
***
# Design Addressing
To start, the following table was created to specify VLANs, hosts, and network information needed to build the network.

![image](https://github.com/user-attachments/assets/054b9e41-7f11-40bd-99f9-421be2f35688)
***
# Network Build
## Switch Configurations
Next, the VLANs were added to the VLAN database and configured onto the edge-layer switches. The four switches were configured like so:

![image](https://github.com/user-attachments/assets/d5f2a4ff-2930-4bb2-94fc-f54b94eae68e)

![image](https://github.com/user-attachments/assets/8cb56dce-9224-40fa-882c-b925381ec16c)

![image](https://github.com/user-attachments/assets/02eb7ca9-1a1f-4971-89ef-fdc21b63ad91)

![image](https://github.com/user-attachments/assets/c48d2554-e84b-4374-a666-554d785593ef)

**Note**: In the config terminal for the switches, using commands such as ```interface range FastEthernet 0/x-y``` in _(config)_ and ```switchport access vlan x``` in _(config-if-range)_ will be useful and more efficient by allowing the user to configure multiple ports at a time and define the VLAN for all ports that are in the range, respectively.

## End User Device Configurations