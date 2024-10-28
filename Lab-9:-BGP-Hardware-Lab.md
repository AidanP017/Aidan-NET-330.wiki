# Purpose
In this lab, we grouped up and configured BGP for a part of a larger network. Specifically, we managed the third router in the AS 1010 network (Vermont-ISP) and established connections between the AS 3033 network (BTV-Router) and AS 2054 network (Pacific-ISP).
***
# Assignments
The following table was used for configurations.
| Network Name                  | Network Address | Subnet Mask     |
| ----------------------------- | --------------- | --------------- |
| Vermont-ISP to Pacific-ISP    | 192.168.1.1/30  | 255.255.255.252 |
| Vermont-ISP to Burlington-BTV | 192.168.2.1/30  | 255.255.255.252 |
***
# Consoling Into Switch
Reference the associated section from [Lab 4-1](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-4%E2%80%901:-Small-Enterprise-Class-Lab#consoling-into-switch) to console into the switch using PuTTY.
***
# Clearing Previous Configurations
After consoling into the router, we first cleared any instances of previous configurations.

```
write erase
reload
```
***
# Configuring the Hostname
Next, we started configuring the router by first setting the hostname.

```
enable
conf t
hostname Vermont-ISP
```
***
# Configuring the Interfaces
Then, we configured the interfaces in relation to the two autonomous systems.

```
int fa0/0 (to Burlington-BTV)
ip address 192.168.2.1 255.255.255.252
no shut
exit
int fa0/1 (to Pacific-ISP)
ip address 192.168.1.1 255.255.255.252
no shut
exit
```