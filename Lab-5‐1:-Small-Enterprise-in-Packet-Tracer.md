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
The next step was to configure the DHCP server. First, the proper address was assigned in relation to the default VLAN.

![{09E920DC-565E-44C5-A6C0-123B047AB1F9}](https://github.com/user-attachments/assets/8815f7d3-7940-4140-8f21-d130f81954d9)

We also created DHCP pools for the client VLANs (Clinic, Visitor, Office, and Counseling).

![{498CF8A9-C5B5-4E82-A710-CA3F7DF9BA18}](https://github.com/user-attachments/assets/b1eeeb7a-9683-424a-9edf-09644417d21e)

Then we connected the server to the Data Center Core switch.

![{1A51C322-63B4-4C5A-A7DD-2837736E9BA4}](https://github.com/user-attachments/assets/30aecb2c-c37a-4eec-bb67-5cddc1f9fba1)

Lastly, we enabled DHCP on the router and assigned the IP helper address for each VLAN. In this case, the IP address of the DHCP server was 10.21.7.2.

![{EFB42443-1AA0-49BB-AC74-BEDACCAF540F}](https://github.com/user-attachments/assets/cebb82bf-f8b8-484f-8da5-0693f830e073)

If configured successfully, a client connected to the router should be able to request a proper DHCP address. The screenshot below shows a client assigned to the Clinic VLAN.

![{B66007A6-08CB-466C-8875-E645905FB460}](https://github.com/user-attachments/assets/63c06646-b58f-4943-9e53-8c069554ba90)

To further test connectivity, another client was added to the North Wing Edge switch on a port that was assigned to the Visitor VLAN. The screenshots below show the Visitor client requesting a proper DHCP address and pinging with the Clinic client.

![{63893CEE-BA00-455F-9207-C916748A0A38}](https://github.com/user-attachments/assets/1a310cd4-0d8b-42bf-8c59-fed5076db523)
![{AAEBAAA5-3AA7-4910-80F5-96DA3D2E8706}](https://github.com/user-attachments/assets/616418fe-0c9a-4007-b84b-8e7c61cecde5)

## South Wing
For the South Wing equipment, the same processes for all of the [North Wing](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-5%E2%80%901:-Small-Enterprise-in-Packet-Tracer#north-wing) equipment were repeated.
* Adding the VLANs.
* Configuring the trunk ports to connect to the router and Edge switch.
* Assigning 6 ports to the Clinic VLAN.
* Assigning 4 ports to the Visitor VLAN.
* Assigning 6 ports to the Office VLAN.
* Configuring the trunk port to connect to the Core switch.

To test connectivity, the Clinic-01 workstation from the North Wing pinged the Clinic-07 workstation from the South Wing and vise versa, both of which were assigned to vlan 10.

![{B5EE8F56-BAD7-484F-9321-343FC8AD174C}](https://github.com/user-attachments/assets/29e10903-d0e9-4240-86df-76e91d185e43)

Here is a glimpse of the appearance of the network itself with the North Wing and South Wing equipment configured.

![{8B3A3022-1301-430C-85D0-E42A1E6B9894}](https://github.com/user-attachments/assets/9a6b0386-abf7-467c-8c37-c2912734a753)

## DNS Server
Next, we configured the DNS server in the network to assign to clients and enable DNS resolution.

First, we set up the IP information for the DNS server itself.

![{A6BA6326-3FB2-402B-8852-52D021D731DE}](https://github.com/user-attachments/assets/0f5b3027-60b0-4ae3-ae02-522e167cb0ce)

Next, we enabled DNS services on the server and created type A Records for the two servers (DHCP and DNS). An IP address of 10.21.7.3 was used for the DNS server and record while the DHCP IP address was copied over (10.21.7.2).

![{4A067368-C0B3-4AC8-9072-7F4CB6F0B992}](https://github.com/user-attachments/assets/a58ae9d3-8124-43ae-93f8-3b16333a4c65)

The DNS server was then connected to the Data Center Core switch like the DHCP server.

![{1FCEE0CE-C66C-4E22-9902-BFD150C7E86B}](https://github.com/user-attachments/assets/38ae674b-e81f-4e7e-b751-5888b75eb6fe)

Then we added the DNS server to the DHCP server so the former can be assigned to clients.

![{CD8A11C5-20AE-4E23-83D6-C5D9A6F2A45B}](https://github.com/user-attachments/assets/7c735910-2e66-4f32-8213-c3a08e7ae992)

To verify that clients can resolve the DNS server when configured via DHCP, the Clinic-06 workstation was re-assigned. The DNS server should now be there if configured correctly.

![{44EF93B6-F67F-4798-A7B1-586F0FC6FCCA}](https://github.com/user-attachments/assets/a11faff1-f437-4f65-8bd2-98f61bdbbe8a)

## Counseling Center
After configuring the above equipment, we configured the interfaces for the Counseling Center. First, we connected the Counseling Center Edge switch to the Counseling-01 and Counseling-02 workstations on the ports FastEthernet0/2 and FastEthernet0/3, respectively.

![{863E0EDA-4C93-4E9A-AAF7-1973BEE2BB7E}](https://github.com/user-attachments/assets/94f4251b-dfef-42f5-91c8-acab52f4b541)

Then we added vlan 40 (Counseling) to the switch and assigned it to the two workstations.

![{5ECB4351-ED1A-4645-B8B3-79EC72C0CC94}](https://github.com/user-attachments/assets/eb184a14-bbc7-462c-8e33-798fcbe099fd)
![{7F7593C8-DF9F-489B-ABC7-A03D4881A8DE}](https://github.com/user-attachments/assets/eb7ce9c9-caac-4188-9c40-af6e9d5484ee)

If configured correctly, both workstations should be able to request DHCP addresses that include the DNS server.

![{DCF4A6CC-7E4E-40D2-BE4F-410B2CE16101}](https://github.com/user-attachments/assets/794c0fad-2867-4a6f-85b0-a93388863be7)
![{BB2E5874-6B72-42E6-99C4-AB621B0B79B7}](https://github.com/user-attachments/assets/679fc9c3-ed4a-4a21-bd52-c6d2f6d4339f)

### Completed Workspace
![{B5150C22-6F91-4314-995A-0234509040C6}](https://github.com/user-attachments/assets/0905a8af-9560-447f-b3ef-37eb2fd05252)
***
### Troubleshooting
There was an issue with the default vlan 1 being turned off which was preventing IP addresses from being assigned to clients using DHCP. By running the following commands in the router CLI, I was able to enable vlan 1 and properly obtain IP addresses using DHCP.

![{349536BE-42FA-4858-BADF-BA0F509D263D}](https://github.com/user-attachments/assets/d6b1bb0d-b2b0-46be-b418-3893a5610710)