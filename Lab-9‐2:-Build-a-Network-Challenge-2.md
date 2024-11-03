# Purpose
For this lab, we expanded on the work of [Lab 9-1](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-9%E2%80%901:-Build-a-Network-Challenge) to configure BGP for the remainder of the workspace.
***
# Assignments
The following table was used to configure the remainder of the workspace outside of the Foster network.

| Network Name                | Network Address | Default Gateway |
| --------------------------- | --------------- | --------------- |
| VermontISP-PacificISP       | 192.168.1.0/30  | 192.168.1.1     |
| BTV-VermontISP              | 192.168.2.0/30  | 192.168.2.1     |
| PacificISP-Partner Co.      | 192.168.3.0/30  | 192.168.3.1     |
| PacificISP-Customer Co.     | 192.168.4.0/30  | 192.168.4.1     |
| Partner Co.                 | 10.15.6.0/24    | 10.15.6.1       |
| Customer Co.                | 10.200.24.0/24  | 10.200.24.1     |
***
# Additional BTV Router Configuration
To start, we made some additional configurations to the BTV Router.

First, we set the default route of 0.0.0.0 0.0.0.0 to 192.168.2.1, which goes to the Vermont-ISP network.

![{4237EE8C-B99A-43B0-8F58-6CEF6F04D3CA}](https://github.com/user-attachments/assets/47930da9-1331-4196-8863-89abced7d300)

Next, we ran the command ```default-information originate``` in the OSPF config to send the default route to the other routers in the area.

![{266A623A-27E4-4F70-ADF7-F89B62798C56}](https://github.com/user-attachments/assets/c2639ca6-7219-46b9-8ca0-cf3e2f7e5159)

Then we ran the command ```redistribute ospf 1``` in the BGP config to advertise all of the Foster network routes. **3033** refers to the AS number for the router.

![{0B31F4EC-FC03-441D-90A0-CB27F82AE656}](https://github.com/user-attachments/assets/90e7fe3f-cdec-43fc-82fb-b3c4662b387c)

Lastly, we configured FastEthernet0/1 to connect to the Vermont-ISP network.

![{A814E675-C38E-45AB-881C-5FE383241B87}](https://github.com/user-attachments/assets/5834474e-1f58-46cc-a3b3-6cfb46bc00bd)
***
# Vermont-ISP Configuration
Next, we configured the Vermont-ISP router first starting with the hostname.

![{F07DC4B1-16C6-4DD9-9B25-9FF72E50C505}](https://github.com/user-attachments/assets/20217f66-ea78-4da7-a1a7-a96f6e48f333)

We configured FastEthernet0/1 going towards the BTV Router.

![{3EC7837F-30AD-478E-A58F-478CB556E6FF}](https://github.com/user-attachments/assets/f9b4d755-fbef-4749-b760-bd9e2c5dd791)

Then we configured FastEthernet0/0 going towards the Pacific-ISP router.

![{58B1B51F-CD08-4B96-B894-59E066016461}](https://github.com/user-attachments/assets/c12dc359-83a4-4be8-a8c0-ebf368489609)

Lastly, we configured BGP by defining the AS for the router and establishing peers---those being the 192.168.1.2 and 192.168.2.2 addresses.

![{FDAABE58-8A61-4AF9-BB41-91A9E855A6D7}](https://github.com/user-attachments/assets/62b52d68-3776-4e0b-bd16-9d2af17966a4)

We also advertised networks within the router's AS.

![{1F751012-EC5D-4DBE-AE03-9D6AEDDDD91D}](https://github.com/user-attachments/assets/044e0db9-d8bc-49f4-8a12-428eb6674565)
***
# Pacific-ISP Configuration
Then we configured the Pacific-ISP router in a similar manner to that of the [Vermont-ISP router.](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-9%E2%80%902%3A-Build-a-Network-Challenge-2/_edit#vermont-isp-configuration)

Here, the hostname was configured as well as the interfaces for FastEthernet0/0, 0/1, and Serial0/1/0 which correspond to the VermontISP-PacificISP, PacificISP-Partner Co., and PacificISP-Customer Co. networks, respectively.

![{55A1D747-DC77-410A-9268-49251DC5D001}](https://github.com/user-attachments/assets/cd9f1f44-c018-4bdd-abc7-e189e1f18f02)

Then we configured BGP for the router and established its peers---those being the 192.168.1.1, 192.168.3.2, and 192.168.4.2 addresses.

![{C12F4C74-DDAB-470A-A32F-847F640447D7}](https://github.com/user-attachments/assets/6d6cb442-a1e3-4504-9938-519f31b3ebfb)

We also advertised networks within the router's AS.

![{8774C23C-17EA-4FC1-947B-29ECB4AF459E}](https://github.com/user-attachments/assets/f785df2b-74d1-46f0-aa52-67920341e9a4)
***
# Partner Co. Configuration
Next we configured the Partner Co. router.

FastEthernet0/0 corresponds to the PacificISP-Partner Co. network, while 0/1 corresponds to the Partner Co. network.

![{72BC556F-AA28-4DD4-9B2E-E59D402DCE0E}](https://github.com/user-attachments/assets/aeb4e4e9-4da0-40f1-aaac-4b449e4750e7)

Then we configured BGP for the router and established its peer---that being the 192.168.4.1 address. We also advertised the network within the router's AS---that being the 10.15.16.0 network.

![{AC06F0C8-671C-4E6C-BBC9-8775EE196B05}](https://github.com/user-attachments/assets/120d5b61-955f-467e-a381-dc032ee0fdc2)
***
# Customer Co. Configuration
Finally, we configured the Customer Co. router in a similar manner to that of the [Partner Co. router.](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-9%E2%80%902%3A-Build-a-Network-Challenge-2/_edit#partner-co-configuration)

Serial0/1/0 corresponds to the PacificISP-Customer Co. network, while FastEthernet0/0 corresponds to the Customer Co. network.

![{8F49AE23-C98D-4419-A1D2-8A1B22EDCD5B}](https://github.com/user-attachments/assets/0db09647-de6d-4d23-ba0e-8211fdcf9357)

Then we configured BGP for the router and established its peer---that also being the 192.168.4.1 address. We also advertised the network within the router's AS---that being the 10.200.24.0 network.

![{AFC0F6F9-78B9-4A16-B0FF-60125AE157F8}](https://github.com/user-attachments/assets/bc6f8c4f-0f8f-4d8c-a931-a3c23ae8a747)
***
# Troubleshooting
When attempting to establish connectivity, I was not able to get successful pings between the Customer PC and Data Center Station.

The first thing I troubleshooted was the BTV router's BGP to establish its peer---that being the 192.168.2.1 address from the Vermont-ISP router.

![{2294190F-5EE2-4FAA-86D4-7095A1BCDB35}](https://github.com/user-attachments/assets/18b42fbe-8107-46e0-aef0-33fa869983ef)

The next thing I noticed was that the default gateway for the Partner Co. laptop was not configured. I manually configured and verified it.

![{492D96D2-4709-48B8-A131-64F34F40989A}](https://github.com/user-attachments/assets/a181d5a9-c3d9-46ed-9b04-30c2de7b9d1a)

I also noticed one last issue with the Partner Co. router where I misconfigured the BGP peer. Instead of 192.168.4.1 which corresponds to the PacificISP-Customer Co. network, it should have been configured for 192.168.3.1 which corresponds to the PacificISP-Partner Co. network as it should.

![{D52529E9-638A-4B28-A6EE-0326060F516A}](https://github.com/user-attachments/assets/cca803a9-206b-445a-929d-b1ad02db921c)

**Note:** Remember to enter the command ```copy run start``` on each of the routers to save their configurations when closing the file or resetting the environment.
***
# Connectivity Testing
After performing these troubleshooting tasks, I was able to get successful pings between the Customer PC and Data Center Station.

![{342A1257-B1F1-435A-B1A5-6A31AE61E67D}](https://github.com/user-attachments/assets/66a98055-2ad1-4528-ba30-ec063319abe2)

Running the command ```sh ip route``` also allowed me to verify that the BGP configurations were properly established and added to the routing tables in the routers below.

![{34450F1D-B3FD-4135-B074-2744C9404B9A}](https://github.com/user-attachments/assets/e36f4e00-9817-4a9a-9389-a0154ddea457)

![{8B24D3BF-B9A0-4BF2-98ED-54C365A12382}](https://github.com/user-attachments/assets/0485707c-6e02-41e0-be9d-212ded8794db)

![{C74BCA00-03D9-4E69-B48C-E62928A4F546}](https://github.com/user-attachments/assets/19421fe6-6db5-4995-89cb-52399f3302a9)