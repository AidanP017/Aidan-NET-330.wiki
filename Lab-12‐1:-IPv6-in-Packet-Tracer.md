# Purpose
In this lab, we used Cisco Packet Tracer to configure IPv6 in a workspace so that Champlain College and Middlebury College hosts can ping each other successfully.
***
# Prefixes
The following prefixes were used to assign for each network.

| Network                                      | Prefix              |
| -------------------------------------------- | ------------------- |
| Champlain College                            | 2620:E4:C000::/64   |
| Middlebury College                           | 2001:1890:139D::/64 |
| VTEL ISP (connects Champlain and Middlebury) | 1800:2200:185::/64  |

# Configuring the Champlain Router
To start, we configured the Champlain router by first assigning a general prefix for its internal network.

![image](https://github.com/user-attachments/assets/9e08fde9-303d-41a4-a759-1c55ddd564d9)

Then, we configured the port of FastEthernet0/1 with an IP address based on the named general prefix.

![image](https://github.com/user-attachments/assets/7e644a8c-0bbe-4133-b2d9-08bef1181521)

Lastly, because IPv6 is not enabled by default due to Cisco not routing IPv6 traffic between directly connected interfaces as with IPv4, we needed to enable this.

![image](https://github.com/user-attachments/assets/f2a15bae-41d8-4099-8c36-5613a0fb4dde)
***
# Configuring the Champlain Host Using SLACC
Next, we configured the Champlain host using SLACC, a service that auto-assigns an IP address based on the local router's prefix and the host's MAC address.

In **Desktop > IP Configuration** on Champlain Host, set the IPv6 configuration to **Automatic**. This should result in an IPv6 address being assigned automatically based on the Champlain prefix.

![image](https://github.com/user-attachments/assets/2f8d57ff-7e7d-48d8-ba44-d84e85bd6f90)

Pinging the host at 2620:e4:c000::1 should also succeed.

![image](https://github.com/user-attachments/assets/0260c2bb-0853-428d-b7f3-97a7006cc848)
***
# Configuring the Middlebury Router
Next, we configured the Middlebury router in a similar manner to that of the [Champlain router.](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-12%E2%80%901:-IPv6-in-Packet-Tracer#configuring-the-champlain-router)

