# Purpose
In this lab, we used Cisco Packet Tracer to configure OSPF for a small enterprise network with four routers.
***
# Assignments
The following table for IP addressing was used to configure the network:

| Network Name               | Network Address | Subnet Mask     | Default Gateway | Router Acting as Gateway |
| -------------------------- | --------------- | --------------- | --------------- | ------------------------ |
| Border-to-Data Center      | 10.17.1.0       | 255.255.255.248 | 10.17.1.1       | Border-Router            |
| EastRouter2-to-Data Center | 10.17.1.20      | 255.255.255.252 | 10.17.1.21      | East-Router              |
| DataCenter-to-WestRouter4  | 10.17.1.32      | 255.255.255.252 | 10.17.1.33      | Data-Center-Router       |
| East                       | 10.17.20.0      | 255.255.255.0   | 10.17.20.1      | East-Router              |
| West                       | 10.17.40.0      | 255.255.255.0   | 10.17.40.1      | West-Router              |
***
# Border Router Configuration
To start, we configured the Border Router by first setting its hostname.

![{5C162898-706B-44DA-B144-BC46AC12931C}](https://github.com/user-attachments/assets/85f7ec16-04c3-43f7-b1f3-b7ee0b6bf2cb)

Then we configured the port GigabitEthernet0/0 which connected to the Data Center Router.

![{0E69D2E1-744E-4BE7-A171-5357CB45FE1D}](https://github.com/user-attachments/assets/23efc72c-f471-457a-ada9-776bf76278c1)

Lastly, we configured OSPF on the router.

![{872CB582-3BF6-4E6F-8ED3-FE084FA44A7C}](https://github.com/user-attachments/assets/cadc0614-34eb-4668-92e9-3f22b542513e)
***
# Data Center Router Configuration
Next, we configured the Data Center Router by following largely the same steps.

![{8EC9B34F-D482-4F59-9230-971CBA688543}](https://github.com/user-attachments/assets/652bbce7-3c0d-43bf-a3f5-b77d6553a3f6)

The ports of GigabitEthernet0/0, 0/1, and 0/2 were also configured in relation to the [Assignments table.](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-8%E2%80%901B:-OSPF-in-Packet-Tracer#assignments)

![{EEF69AEE-B88E-47F6-896A-8712780E0200}](https://github.com/user-attachments/assets/8f8c011c-d34d-4067-9acd-4203a50a18a6)

OSPF was lastly configured on the router for the three networks.

![{90F21E17-958A-4542-A540-4714CBB6D9CE}](https://github.com/user-attachments/assets/d7ea904d-1a12-4948-8e24-60e7dd8bcf35)
***
# East Router Configuration
After this, we configured the East router.

![{B0EECFED-A8AB-4992-834B-9C3888CAE7F4}](https://github.com/user-attachments/assets/772e2d01-a55c-4e8c-9340-4106fef971ed)

The ports of GigabitEthernet0/0 and 0/1 were configured referencing the table.

![{AF32FE03-FEB0-4456-9FF3-174FFC64508F}](https://github.com/user-attachments/assets/23557a5a-b9be-46dc-bbff-db81e65af509)

And OSPF was configured for the two networks.

![{B5107943-0AD7-44BE-8D02-BB8D1AF1A174}](https://github.com/user-attachments/assets/f7ee8efc-6cb6-455c-a69c-f213aee28ea7)
***
