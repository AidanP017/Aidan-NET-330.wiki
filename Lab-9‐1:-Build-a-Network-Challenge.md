# Purpose
In this lab, we used Cisco Packet Tracer to configure part of a workspace including the Foster 202 Company Network, interfaces, VLANs, and OSPF routing.
***
# Assignments
The following table was used for assigning IPs in the Foster network.

| Network Name    | Network Address | Default Gateway |
| --------------- | --------------- | --------------- |
| BTV-MTL Link    | 172.16.0.0/30   | 172.16.0.1      |
| BTV Users       | 172.16.5.0/24   | 172.16.5.1      |
| BTV Data Center | 172.16.6.0/24   | 172.16.6.1      |
| BTV Core        | 172.16.10.0/24  | 172.16.10.1     |
| MTL Network     | 172.16.20.0/24  | 172.16.20.1     |
***
# BTV Router Configuration
First, we configured the routers in the network starting with the BTV Router.

Starting with the configuration of FastEthernet0/1, which was configured for the BTV Core network.

![{75A1AB39-9645-40E3-8A23-811DF09E9C05}](https://github.com/user-attachments/assets/98c04bc1-b406-4ce9-a9c0-a38c5a2328b5)

Then with the configuration of Serial0/1/0, which was configured for the BTV-MTL Link network.

![{1AE66461-B39D-4BB8-B511-B19A428233D7}](https://github.com/user-attachments/assets/fb2f714a-dcc3-4927-b8f7-775fe08fcd38)

Lastly, we configured OSPF routing for the two configured networks.

![{A5678C2F-10FD-4BC3-860B-1027666648AB}](https://github.com/user-attachments/assets/0348b6ce-20ae-4e9d-a8f1-fca1834b451e)
***
# MTL Router Configuration
Next, we configured the MTL Router in a similar manner.

This time, OSPF routing was set up for the MTL network as well as the BTV-MTL Link network.

![{2B4864A6-A953-4DB4-B784-68D97B8A20B8}](https://github.com/user-attachments/assets/9f4c4cad-2853-4035-854a-f8f19de4c34a)
***
# BTV-Dist-Multi-Layer Switch Configuration
The last network device configured was the BTV-Dist-Multi-Layer Switch, which would also be used to host VLANs.

VLANs 5, 6, and 10 were created in relation to the networks in the [table.](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-9%E2%80%901:-Build-a-Network-Challenge#assignments)

![{6E20EC23-D702-4A2A-A2C0-1BAFD2F57624}](https://github.com/user-attachments/assets/4f41ae8f-1394-4771-8374-81bd72890380)

FastEthernet0/2 and 0/6 were assigned as access ports for VLANs 5 and 6, respectively.

![{680D7298-4881-4355-827A-B3E20D2D6F75}](https://github.com/user-attachments/assets/cd813221-9aef-4145-a348-b60c17f1b31e)

FastEthernet0/1 was assigned as an access port for VLAN 10 to connect to the BTV-Router.

![{62297673-4951-44F0-B715-9F465E5D567D}](https://github.com/user-attachments/assets/743b63b7-fc5a-416c-8396-7fa96347f4a3)
***
# Troubleshooting
![{6B3E7702-FC59-48E6-BB95-27C10EF2C067}](https://github.com/user-attachments/assets/731c15d0-ca01-41bb-ac58-16268e749889)

![{7FA6436D-BDB9-4213-8F57-ED57CEF47003}](https://github.com/user-attachments/assets/bff8cbb2-8413-4fbb-8a18-d245ecaf9acb)

Wrong port. Needed to be fa0/0, not fa0/1.

![{2A789D7A-93A5-4653-A515-7FA262552667}](https://github.com/user-attachments/assets/ac59bb1f-6fda-4f6c-8a05-7a9a4ab4de87)

Removed IP address for vlan 1.

![{2B377B1D-3894-4D4F-8F4E-9426DBAE667F}](https://github.com/user-attachments/assets/e195bdb8-2188-4555-aaf5-5cde1aec3de6)

![{E012B29C-FBF1-4718-ABF9-372EE229E6E6}](https://github.com/user-attachments/assets/e35b20b4-ecb0-46b1-b9be-6e48c2355bec)

![{8A4F8FFF-C8EA-4903-AE2C-C3CBEE025489}](https://github.com/user-attachments/assets/9d455d63-f1b2-4744-8939-1aabb64fda87)

![{39409D66-AFB4-4628-843A-79C6739C9C97}](https://github.com/user-attachments/assets/40e3473f-90c6-44e3-a262-25ddbe829e83)