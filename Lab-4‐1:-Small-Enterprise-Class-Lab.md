## Purpose
For this lab, we grouped up and configured a small enterprise using our workstations and physical equipment. Our group configured Clinic and Admin users in the Yonder group in order to ping the two for establishing connections.
***
## Multi-Layer Switch Configuration
First, we configured the multi-layer switch after connecting it physically. We started by setting the hostname by typing ```hostname Yonder-MLS```.

Then we enabled routing to be configured on the switch: ```ip routing```

Next, we set up the VLANs 400 and 410 for the Clinic and Admin users, respectively.

```int vlan 400``` --> ```name clinic```

```int vlan 410``` --> ```name admin```

Then we set up the IP addresses to be used for each VLAN.

```int vlan 400``` --> ```ip address 192.168.40.1 255.255.255.0```

```int vlan 410``` --> ```ip address 192.168.41.1 255.255.255.0```

After this, we configured the trunk ports and defined how the packets are tagged.

```int ga4/0/45``` --> ```switchport mode trunk``` --> ```switchport trunk encapsulation dot1q```

```int ga4/0/47``` --> ```switchport mode trunk``` --> ```switchport trunk encapsulation dot1q```

Finally, we saved the configurations to finish setting up the multi-layer switch: ```copy run start```

![image](https://github.com/user-attachments/assets/aae4be34-aa60-4fe0-8d7a-a50068377987)
***
# North Edge Switch Configuration (Clinic)
Next, we configured the north edge switch that would be associated with the Clinic PC. Similar to the multi-layer switch, we first set the hostname for the switch by typing ```hostname yonder-clinic-sw```.

Then we configured the VLANs and specified their proper names.

```vlan 400``` --> ```name clinic```

```vlan 410``` --> ```name admin```

We had to assign ports on the physical switch to be used as trunk and access ports. We chose to configure port 19 as the trunk port.

```int gi1/0/19``` --> ```switchport mode trunk``` --> ```switchport trunk encapsulation dot1q```

![{C2889ED5-E6BE-40DF-AE38-FDE3D2BE91EE}](https://github.com/user-attachments/assets/7f2e65f7-d902-4a28-bafa-807d47b2c131)

Then we configured port 1 as the access port.

```int gi2/0/1``` --> ```switchport access vlan 400```

![{B4570BED-22F3-46C4-BDAB-05EC45065407}](https://github.com/user-attachments/assets/6deb1e63-9eb6-4e76-a391-704ccc0bc1a2)
***
# South Edge Switch Configuration (Admin)
After this, we configured the south edge switch that would be associated with the Admin PC by first setting the hostname: ```hostname yonder-admin-sw```

Then configured the VLANs again.

```vlan 400``` --> ```name clinic```

```vlan 410``` --> ```name admin```

The same port was defined for the trunk port, but the access port was configured a little differently using GigabitEthernet2/0/2 instead of GigabitEthernet2/0/1.

```int gi1/0/19``` --> ```switchport mode trunk``` --> ```switchport trunk encapsulation dot1q```

```int gi2/0/2``` --> ```switchport access vlan 410```

With these configurations established and saved, we used our Foster workstations booted to Kali as PCs and connected them to the appropriate switches, setting the proper IP and subnet mask information.
***
# Connection Testing
