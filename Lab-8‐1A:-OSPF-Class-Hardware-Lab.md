# Purpose
In this lab, we grouped up and built a portion of a larger network using OSPF routing configurations.
***
# Assignments
Our group was assigned to configure the **West** router which was required to connect to a PC in the **West** network as well as the Data Center router.

Our part of the network included the following information:

| Network Name               | Network Address | Subnet Mask     | Default Gateway |
| -------------------------- | --------------- | --------------- | --------------- |
| Data Center to West Center | 10.17.1.32      | 255.255.255.252 | 10.17.1.33/30   |
| West                       | 10.17.40.0      | 255.255.255.0   | 10.17.40.1/24   |
***
# West Router Configuration
## Consoling Into The Router
To start, we established connections with the router using PuTTY. This included the following steps:

1. Plugging the router's console cable into my workstation's USB port.
2. Identifying the COM port being used by the router.
3. Powering on the router.
4. Configuring the settings under the **Connection** tab in PuTTY.

   a. Serial line to connect = Identified COM port

   b. Bits per sec = 9600

   c. Data bits = 8

   d. Parity = None

   e. Stop bits = 1

   f. Flow control = None

5. Configuring the settings under the **Serial** tab in PuTTY.

   a. Select "Serial"

   b. Port = Identified COM Port

6. Open the connection.

## Configuring The Hostname
To start, 