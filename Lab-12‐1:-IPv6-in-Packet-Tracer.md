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

The process was largely the same except for using the Middlebury prefix and configuring it accordingly.

![image](https://github.com/user-attachments/assets/9d5f79cb-e508-4a4b-b1c9-98a81c129cc9)
***
# Configuring the Middlebury Host Using SLACC
Similar steps were performed to obtain an IPv6 configuration and verify connectivity on the Middlebury host.

![image](https://github.com/user-attachments/assets/f4805450-854e-4984-bcfe-79db2b1fe849)

![image](https://github.com/user-attachments/assets/66944612-f01e-4cec-917d-b87c7abc7448)
***
# Configuring the VTEL ISP Router
With the two internal networks configured, we next configured the external connections associated with them on the VTEL ISP router.

IPv6 routing was first enabled on the router.

![image](https://github.com/user-attachments/assets/4ce08ec8-4a0c-463a-a29d-f4f6869f6a0d)

Then, we assigned an IP address to the port of FastEthernet0/0 through use of the "eui" shortcut, which sets the prefix and uses that MAC address for the host portion; like the auto-config process for the host interfaces but here is used on the router itself. The VTEL ISP prefix was used for this configuration.

![image](https://github.com/user-attachments/assets/6eab2a14-a57a-47e1-a696-41ad1e375e1c)

The command ```show ipv6 interface brief``` outside of **config** mode should show that the IPv6 address has been assigned.

![image](https://github.com/user-attachments/assets/d30461cc-a18a-4e4e-8ea4-5e288e382d5c)
***
# Configuring ISP on the Champlain and Middlebury Routers
Next, we configured ISP on the Champlain and Middlebury routers to get IPv6 addresses.

![image](https://github.com/user-attachments/assets/4051dbc5-84b7-46e0-877c-ae9339f0f1b0)

![image](https://github.com/user-attachments/assets/436058bb-fc5e-4f88-b9b0-aeea1668e658)

Rerun the ```show ipv6 interface brief``` command to verify that the IPv6 addresses have been assigned on both routers.

![image](https://github.com/user-attachments/assets/f0a9d097-00eb-4e09-aad3-07605a45d944)

![image](https://github.com/user-attachments/assets/d8af4d9f-06ed-43ca-9629-93a2c8373d15)
***
# Configuring IPv6 RIP
On all of the routers, RIP was enabled with a process number so the routes could be broadcasted.

![image](https://github.com/user-attachments/assets/ab0c212e-eaa7-46d0-9771-bd706b16ee99)

![image](https://github.com/user-attachments/assets/cd2bf6c5-05f1-45bd-9313-443ffcee0531)

![image](https://github.com/user-attachments/assets/e2cac4a0-c0db-4497-acf3-0a08fc45ce79)

Running the command ```show ipv6 route``` outside of **config** mode should show all of the networks on each of the routers.

![image](https://github.com/user-attachments/assets/f9214f85-b125-4db8-b38e-fc6b4a384d85)

![image](https://github.com/user-attachments/assets/4f578d06-e9e9-4d44-8b8c-f8ae243569e0)

![image](https://github.com/user-attachments/assets/57229fd2-4a37-485d-b468-3d33d7e1d1da)
***
# Connectivity Testing
If everything was configured successfully, it should be possible to ping between the Champlain and Middlebury hosts via the command prompt.

![image](https://github.com/user-attachments/assets/1783d7a8-5154-4af4-b50a-7c6f7fd2c26c)

![image](https://github.com/user-attachments/assets/61ea1101-6aff-4ab8-a5b2-466841c1b6dc)