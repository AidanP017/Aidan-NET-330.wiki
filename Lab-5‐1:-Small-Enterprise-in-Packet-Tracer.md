# Purpose
In this lab, we used Cisco Packet Tracer to build and configure a small enterprise network for a community healthcare facility.
***
# Pre-Lab
Before doing the lab, we edited the settings for auto file backup intervals in Packet Tracer.

In Packet Tracer, navigate to **Options > Preferences > Miscellaneous** and set the Auto File Backup Interval to 1 minute.

![{16E86496-537C-4282-B512-B6AAF730E586}](https://github.com/user-attachments/assets/f1b3c1b6-f974-4bb0-af55-771a5a7d39b1)

Then save your workspace before starting Auto File Backup.
***
# Network Design
In the case of this lab, the following subnet table was created to outline the configurations for the network.

![{BEDCB7D2-547A-4474-908F-05E7227734A8}](https://github.com/user-attachments/assets/c54187ab-9e1c-43db-8ada-7756e9e0e6db)

Then we designed this network in Packet Tracer.

![{DB2AEFE4-B522-4E95-AC7C-43BFF515A824}](https://github.com/user-attachments/assets/3c4b45cd-6d52-42a6-9d68-a80b48043638)
***
# Network Build
## Hospital Router
Next, we built the network by first configuring the hospital router. The VLANs were established to start.

![{ED0454B8-2488-40B5-BD8F-D9BC285748BA}](https://github.com/user-attachments/assets/ebd72e63-3de4-498d-9a1d-36c62d38477c)

Then we enabled routing and added the IP addresses to the VLAN interfaces.

![{8F6A6C36-3D10-4785-B6C5-481EAD1F7648}](https://github.com/user-attachments/assets/6555dc14-eae6-49be-b010-0fba508d4935)

![{EB30D619-D3D1-4E35-B825-D4993BAEE89A}](https://github.com/user-attachments/assets/09187896-abb1-46ef-80a1-17e53d036194)

Finally, we configured the ports connecting to the Core switches as trunk ports.

![{22D1E9BD-6B9F-4A89-8FB6-D527D90D7C4D}](https://github.com/user-attachments/assets/626f8ec0-7268-4865-883f-2366e4c90ffb)

## North Wing
Next, we configured the North Wing Core switch by first adding the VLANs.

![{3BC898C6-9075-4744-99BF-D9BF02C44F81}](https://github.com/user-attachments/assets/0dd3d1a0-50da-4225-a123-4f9baf971dcd)

Then, we configured the trunk ports connected to the router and the North Wing Edge switch.

![{89DEE7EC-F765-4984-A9D3-46734F5AE629}](https://github.com/user-attachments/assets/7db3c13d-0924-44ab-a009-6febdfa9b296)

Then we configured the North Wing Edge switch by also first adding the VLANs.

![{381A045A-02A5-4D6F-AD65-3D52ABD5B409}](https://github.com/user-attachments/assets/e51374ea-9f62-4e66-94ab-5b33505c6a5e)

Next, we assigned 6 ports to the Clinic VLAN, 4 ports to the Visitor VLAN, and 6 ports to the Office VLAN. Finally, we configured the trunk port connected to the North Wing Core switch on FastEthernet0/1.

![{DE490580-F7A0-4E8A-B690-FE5321836B38}](https://github.com/user-attachments/assets/816434d2-1299-42bf-8dc3-8029ef85cb27)

## Data Center
For the Data Center Core switch, only VLAN 1 was used to minimize configurations. Then the switch was connected to the router as an access port for VLAN 1. The first screenshot shows the switch's port connected to the router, while the second screenshot shows the router's port connected to the switch on FastEthernet0/2.

![{ED4101C3-AE98-42D4-881C-4E66D42F9359}](https://github.com/user-attachments/assets/1309be76-d32c-4899-ae1d-1bdf99c79509)

![{D05601F1-3BC5-40E6-AC86-7EC4BC105F0A}](https://github.com/user-attachments/assets/764369a3-3f56-4568-b214-76232949cd49)

## DHCP Server
The next step was to configure the DHCP server. First, the proper address was assigned in relation to the default VLAN (the last octet was also changed to 100).

![{1B22881C-EC94-487D-A8E8-B958C6B40F4E}](https://github.com/user-attachments/assets/e298561c-1afa-4898-9cee-85dcd8a84cf6)

We also created DHCP pools for the client VLANs (Clinic, Visitor, and Office).

![{0C00EA60-EB6F-4E72-A16F-568A1A7C36E3}](https://github.com/user-attachments/assets/07bb2072-6a8b-4de2-8fe5-b6ee8ed9708e)

Then we connected the server to the Data Center Core switch.

![{1A51C322-63B4-4C5A-A7DD-2837736E9BA4}](https://github.com/user-attachments/assets/30aecb2c-c37a-4eec-bb67-5cddc1f9fba1)

Lastly, we enabled DHCP on the router and assigned an IP helper address.

![{3729462C-1DE5-4F9D-A330-0E401FA6CD02}](https://github.com/user-attachments/assets/bdef65e6-d515-4304-9f40-54afde383177)

If configured successfully, a client connected to the router should be able to request a proper DHCP address.

![{BE959D99-8DA4-4E11-800A-50E21BECB417}](https://github.com/user-attachments/assets/73319ced-a617-4b2e-9936-52c656da476e)

## South Wing
