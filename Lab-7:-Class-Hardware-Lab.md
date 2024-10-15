# Purpose
For this lab, we grouped up and configured internal VLANs that would be used to access a public web server.
***
# Configuration of the Edge Switch
To start, we configured our Edge switch with two VLANs specific to our group:

<u>#1. G5-Admin</u>
* ID: 500
* Network Address: 172-16.50.0/24
* Default Gateway: 172.16.50.1

<u>#2. G5-Staff</u>
* ID: 510
* Network Address: 172.16.51.0/24
* Default Gateway: 172.16.51.1

Configurations were performed by using PuTTY to connect to physical switches.

On the Edge switch, the hostname was first configured.

```
>enable
#conf t
(config)#hostname "Edge-Switch-5"
```

Next, we added the VLANs to the switch.

```
Edge-Switch-5(config-if)#vlan 500
Edge-Switch-5(config-if)#g5-admin
Edge-Switch-5(config-if)#vlan 510
Edge-Switch-5(config-if)#g5-staff
Edge-Switch-5(config-if)#exit
```

Then we configured the interfaces that would use the VLANs as well as the default VLAN (1) and enabled them.

```
Edge-Switch-5#int gi5/0/1
Edge-Switch-5(config-if)#switchport mode trunk
Edge-Switch-5(config-if)#no shut
Edge-Switch-5(config-if)#exit

Edge-Switch-5#int gi5/0/2
Edge-Switch-5(config-if)#switchport mode access
Edge-Switch-5(config-if)#switchport access vlan 500
Edge-Switch-5(config-if)#no shut
Edge-Switch-5(config-if)#exit

Edge-Switch-5#int gi5/0/3
Edge-Switch-5(config-if)#switchport mode access
Edge-Switch-5(config-if)#switchport access vlan 510
Edge-Switch-5(config-if)#no shut
Edge-Switch-5(config-if)#exit
```

Lastly, we ended the process and saved the configuration.

```
Edge-Switch-5#end
Edge-Switch-5#copy run start
```