# Purpose
In this lab, we used Cisco Packet Tracer to build and design a school network.
***
# Design Addressing
To start, the following table was created to specify VLANs, hosts, and network information needed to build the network.

![image](https://github.com/user-attachments/assets/054b9e41-7f11-40bd-99f9-421be2f35688)
***
# Network Build
## Switch Configurations
In Packet Tracer, the VLANs were added to the VLAN database and configured onto the edge-layer switches. The four switches were configured like so:

![image](https://github.com/user-attachments/assets/d5f2a4ff-2930-4bb2-94fc-f54b94eae68e)

![image](https://github.com/user-attachments/assets/8cb56dce-9224-40fa-882c-b925381ec16c)

![image](https://github.com/user-attachments/assets/02eb7ca9-1a1f-4971-89ef-fdc21b63ad91)

![image](https://github.com/user-attachments/assets/c48d2554-e84b-4374-a666-554d785593ef)

**Note**: In the config terminal for the switches, using commands such as ```interface range FastEthernet 0/x-y``` in _(config)_ and ```switchport access vlan x``` in _(config-if-range)_ will be useful and more efficient by allowing the user to configure multiple ports at a time and define the VLAN for all ports that are in the range, respectively.

## End User Device Configurations
Then, the end user devices were configured with the appropriate IP information and connected to the correct ports to ensure connectivity. The FacStaff network (VLAN 100) was assigned as 10.17.11.0/24 with IPs ranging from 10.17.11.1-6 and a default gateway of 10.17.11.7.

![image](https://github.com/user-attachments/assets/1f4e33de-eb2f-4a3e-bda4-3837e4269177)

The Student network (VLAN 110) was assigned as 10.17.8.0/23 with IPs ranging from 10.17.11.1-6 and a default gateway of 10.17.8.7.

![image](https://github.com/user-attachments/assets/cb76d57f-6ac2-4afa-9bc2-fef6a73cbad5)

The StuLab1 network (VLAN 130) was assigned as 10.17.12.0/26 with IPs ranging from 10.17.12.1-2 and a default gateway of 10.17.12.3.

![image](https://github.com/user-attachments/assets/7ab33fc6-d430-4479-ad1e-285b167d0fb6)

And the StuLab2 network (VLAN 140) was assigned as 10.17.12.64/26 with an IP of 10.17.12.65 and a default gateway of 10.17.12.66.

![image](https://github.com/user-attachments/assets/c299b137-bba8-42be-92d5-921fc0ffecd6)

After physically connecting the devices to the switches, devices on the same VLAN and switch should be able to be pinged but not different switches or VLANs.

![image](https://github.com/user-attachments/assets/d8e8dd6d-4868-4e35-8a4a-7cfaee08fd30)

## Trunk Configurations
Next, the four VLANs were added to the VLAN database on the distribution-layer switches.

![image](https://github.com/user-attachments/assets/66366bcf-d82b-4e80-aa60-17f8953582d2)

![image](https://github.com/user-attachments/assets/baa87aaa-ae5b-4dd7-93ae-e7997841aaa0)

Then, the FastEthernet0/1 and 0/2 ports were configured as trunk ports for both of the switches. The screenshots below show this for the 0/1 port on the East-Core-Switch-01 switch and the 0/2 port on the West-Core-Switch-01, respectively.

![image](https://github.com/user-attachments/assets/db222d86-4cee-491d-aeae-fd04cf80a0df)

![image](https://github.com/user-attachments/assets/a89bb3e8-5ee7-4cf5-9fc7-423c6b269922)

Lastly, the trunk ports were configured for the edge-layer switches to FastEthernet0/1. The screenshots below show this for the East-Edge-01 switch and West-Edge-02 switch.

![image](https://github.com/user-attachments/assets/05d89e00-df2b-424a-93d0-f6981639c71d)

![image](https://github.com/user-attachments/assets/fe6cc1fc-1eb7-4a17-91b9-a524155819ae)

## Connecting Edge-Layer Switches to Distribution-Layer Switches
After connecting the edge-layer switches on port FastEthernet0/1 to the distribution-layer switches on ports FastEthernet0/1 and 0/2 using cross-over cables, it should now be possible to ping between two systems on the same VLAN despite being connected to different switches.

![image](https://github.com/user-attachments/assets/d9cc60bd-896f-437f-84b1-99431320d716)

## Enabling Routing
Using the East-Core-Switch-01 switch as the router, multi-layer routing was enabled and the VLANs were added to the CLI. The latter task was accomplished by assigning the default gateway and subnet mask as the router address associated with each VLAN. 

![image](https://github.com/user-attachments/assets/582be6ef-0a2e-4697-89ad-64412d2158a0)

![image](https://github.com/user-attachments/assets/105a1990-53e3-48cd-a21a-89424a47ded1)

**Note**: When typing in the CLI, using the command ```ip routing``` in _(config)_ will allow the user to enable routing on multi-layer switches. In addition, typing in the name of a VLAN such as ```interface vlan 100``` in _(config)_ and typing in the router address associated with said VLAN such as ```ip address 10.17.11.7 255.255.255.0``` in _(config-if)_ will allow the user to enter the configuration mode for the specified VLAN interface as well as set the IP information for the VLAN, respectively.

When this is accomplished, it will now be possible to ping between two systems that are on different VLANs in EAST.

![image](https://github.com/user-attachments/assets/3fdc0421-4006-446e-a7b9-23610db1a880)

## East-West Trunk Configuration
Finally, the GigabitEthernet0/1 ports on the East and West core switches were configured as trunk ports and connected using cross-over cables.

![image](https://github.com/user-attachments/assets/08017847-9311-474b-b180-b8cfd06dfc61)

![image](https://github.com/user-attachments/assets/a1cb69e8-1c0b-4df6-a83d-3bf349bdaa6b)

Once configured and connected, all devices should now be able to be pinged across the network regardless of the associated VLAN.

![image](https://github.com/user-attachments/assets/a2f8951c-0cb7-4002-b6b5-573e3fe589f8)