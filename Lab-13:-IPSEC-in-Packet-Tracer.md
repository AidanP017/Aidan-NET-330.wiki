# Purpose
In this lab, we used Cisco Packet Tracer to configure site-to-site IPSEC for the Champlain and Middlebury college servers.
***
# Assignments
The following assignments were used for the networks.

| Network                    | Network Address |
| -------------------------- | --------------- |
| Champlain College Private  | 172.16.84.0/24  |
| Champlain College Public   | 216.93.144.0/24 |
| Middlebury College Public  | 140.230.18.0/24 |
| Middlebury College Private | 192.168.25.0/24 |
***
# Configuring the Interfaces
To start, we configured the appropriate interfaces for both networks.

## Champlain Server

![image](https://github.com/user-attachments/assets/dacdf657-43de-471a-98c5-656cae271992)

## Middlebury Server

![image](https://github.com/user-attachments/assets/82b82e8e-f21f-48c1-95e3-d0dedfe3232e)

## Champlain Router

![image](https://github.com/user-attachments/assets/e034e11d-8538-4946-a60d-324ee83b473b)

![image](https://github.com/user-attachments/assets/6dd117a3-4a2c-4f44-b6a6-ac5b9575cf10)

![image](https://github.com/user-attachments/assets/0281e241-5249-458a-935f-e9435b361652)

## Middlebury Router

![image](https://github.com/user-attachments/assets/e7615d3c-a6e8-4a02-bd9c-ad473fa1e6e1)

![image](https://github.com/user-attachments/assets/bb654937-dc56-48ec-921f-de83f80e68ca)

![image](https://github.com/user-attachments/assets/097bb4e2-6634-4083-a1a7-87b4e08b0746)

## VTEL ISP Router

![image](https://github.com/user-attachments/assets/7ed80cb2-6c11-4adc-826e-3a21882ef163)

## Connectivity Testing
After configuring, it should be possible to ping between the Champlain and Middlebury routers based on their public IPs.

![image](https://github.com/user-attachments/assets/1b20649f-7d09-49b6-8467-9eed7f5a7aad)

![image](https://github.com/user-attachments/assets/cb876f83-32ec-4e98-be2e-7ec328756fba)

![image](https://github.com/user-attachments/assets/8e44a4ce-d6f4-4e8d-b085-68ea9e7dafb3)
***
# Additional Configurations on the Champlain Router
Some additional configurations were made to the Champlain router including an access list, ISAKMP policy, and IPSEC policy.

## Access List
For the access list, it is given a number of 101 (must be above 100) and permits traffic from the source address of 172.16.84.0/24 to the destination address of 192.168.25.0/24.

![image](https://github.com/user-attachments/assets/851a34c9-84a5-4628-94d3-a241d250deb0)

## ISAKMP Policy
The first part of the IKE configuration will create an ISAKMP policy with the number "10" and the shared authentication key of "NET330". The encryption, key exchange, and DH methods were also configured in correspondence with Middlebury's public IP (140.230.18.1).

![image](https://github.com/user-attachments/assets/c14db735-e92a-4746-9b3b-cafe65728d02)

## IPSEC Policy
The IPSEC policy is set up to configure the parameters for the internal tunnel that will transfer data between the two networks.

First, we created the transform-set "VPN-SET" using **esp-aes** and **esp-sha-hmac** as the cryptographic settings.

![image](https://github.com/user-attachments/assets/05dfcb85-8373-40c2-945a-bde7bcd7a80d)

Then, we created the crypto map "VPN-MAP" that binds all of the Phase 2 parameters together. The sequence number "10" is used and the map is identified as an **ipsec-isakmp** map.

![image](https://github.com/user-attachments/assets/c09a2a7f-128d-4cca-ba53-ac651ae7fc00)

After binding the crypto map to the outgoing interface, it should be set up.

![image](https://github.com/user-attachments/assets/567b6313-2086-4799-ba47-1badf5785235)
***
# Additional Configurations on the Middlebury Router
The same additional configurations as the [Champlain router](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-13%E2%80%901:-IPSEC-in-Packet-Tracer#additional-configurations-on-the-champlain-router) were made on the Middlebury router, but addresses and other settings were reflected where necessary.

## Access List
![image](https://github.com/user-attachments/assets/4d69d555-ac79-40de-89b8-edfa739913d1)

## ISAKMP Policy
![image](https://github.com/user-attachments/assets/c98904f3-a917-4ee1-9f04-19f38cd11269)

## IPSEC Policy
![image](https://github.com/user-attachments/assets/7ab19b4e-182d-4cb8-a2be-9a84feb9813a)

![image](https://github.com/user-attachments/assets/641cb5cf-61a7-4260-95a6-0322055c4317)
***
# Encryption Testing
If everything was configured successfully, the command ```show crypto ipsec sa``` should show encrypted packets in the stats. This should result from pinging between the Champlain and Middlebury servers.

![image](https://github.com/user-attachments/assets/4694a4d0-9943-43c6-b2f6-db68045039d8)

![image](https://github.com/user-attachments/assets/35c06606-3416-4821-8507-b224f8b6a61c)

![image](https://github.com/user-attachments/assets/812cdaf0-e500-41ac-9932-53e276e50bbd)

![image](https://github.com/user-attachments/assets/629d3546-e16d-4141-aa7d-2c368d4ba124)