# Purpose
In this lab, we configured static network address translation in a network on Cisco Packet Tracer to translate the web server's local IP address to a public address.
***
# Router Configurations
To start, we opened up the CLI for Router1 and set the hostname to R1 for ease of referral.

![{1C010F15-AF60-42C4-B10A-F9CB831D054C}](https://github.com/user-attachments/assets/5df8c865-e0d1-4dc3-973a-248f4e0372bb)

Next, we configured and enabled the FastEthernet0/0 port and assigned an IP address of 10.0.0.1 with a subnet mask of 255.0.0.0.

![{965E800C-1246-4103-AB6B-775B75A4974A}](https://github.com/user-attachments/assets/b6797e87-c0a7-4aac-9fa3-d1ac0623b02d)

Then we configured and enabled the Serial0/0/0 port and assigned an IP address of 20.0.0.2 also with a subnet mask of 255.0.0.0

![{136E8F0A-4BC9-41A9-A846-2E626B8D98DB}](https://github.com/user-attachments/assets/39da532c-c499-4ce9-bdbb-902cafe90a4b)

Lastly, we set up IP routing from the switch to the serial port.

![{08E45AFB-2592-4BB3-809A-06115ABD3932}](https://github.com/user-attachments/assets/5b40fee2-677f-44c0-a1de-ee199706f02b)

For Router0, we performed similar configurations with a few additional specifications.

![{CB743AB7-F062-453C-BA0C-0CC3EF83BE1D}](https://github.com/user-attachments/assets/8e86da8f-b42f-4e83-8e2f-69fb8171a611)

![{5FA35B79-7214-405F-8165-0B895ACAB729}](https://github.com/user-attachments/assets/399d0e3d-2161-4a20-a8f3-6781b462e190)

