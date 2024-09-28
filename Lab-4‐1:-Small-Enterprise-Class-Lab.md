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

After this, we configured the trunk ports.

```int ga4/0/45``` --> ```switchport mode trunk``` --> ```switchport trunk encapsulation dot1q```

```int ga4/0/47``` --> ```switchport mode trunk``` --> ```switchport trunk encapsulation dot1q```

Finally, we saved the configurations to finish setting up the multi-layer switch: ```copy run start```

![image](https://github.com/user-attachments/assets/aae4be34-aa60-4fe0-8d7a-a50068377987)
***
