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
