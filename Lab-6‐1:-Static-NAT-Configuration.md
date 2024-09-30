# Purpose
In this lab, we configured static network address translation in a network on Cisco Packet Tracer to translate the web server's local IP address to a public address.
***
# Router Configurations
To start, we opened up the CLI for Router 1 and set the hostname to R1 for ease of referral.

![{1C010F15-AF60-42C4-B10A-F9CB831D054C}](https://github.com/user-attachments/assets/5df8c865-e0d1-4dc3-973a-248f4e0372bb)

Next, we configured and enabled the FastEthernet0/0 port and assigned an IP address of 10.0.0.1 with a subnet mask of 255.0.0.0.

![{965E800C-1246-4103-AB6B-775B75A4974A}](https://github.com/user-attachments/assets/b6797e87-c0a7-4aac-9fa3-d1ac0623b02d)

Then we configured and enabled the Serial0/0/0 port and assigned an IP address of 20.0.0.2 also with a subnet mask of 255.0.0.0

![{136E8F0A-4BC9-41A9-A846-2E626B8D98DB}](https://github.com/user-attachments/assets/39da532c-c499-4ce9-bdbb-902cafe90a4b)

Lastly, we set up IP routing from the switch to the serial port.

![{08E45AFB-2592-4BB3-809A-06115ABD3932}](https://github.com/user-attachments/assets/5b40fee2-677f-44c0-a1de-ee199706f02b)

For Router 0, we performed similar configurations with a few additional specifications.

![{CB743AB7-F062-453C-BA0C-0CC3EF83BE1D}](https://github.com/user-attachments/assets/8e86da8f-b42f-4e83-8e2f-69fb8171a611)

![{5FA35B79-7214-405F-8165-0B895ACAB729}](https://github.com/user-attachments/assets/399d0e3d-2161-4a20-a8f3-6781b462e190)

To test connectivity, we pinged the router addresses of 20.0.0.1 and 30.0.0.1 from one of the PCs in the network.

![{B4954098-FD26-45A3-B123-3F5EB8F26365}](https://github.com/user-attachments/assets/7ce24677-247f-4cdd-9da6-d57502da0d38)
***
# Static NAT Configuration
Next, we configured static NAT on Router 1 to be able to ping the web server using its NAT address of 50.0.0.1.

We first defined the FastEthernet0/0 port as the inside of the NAT network.

![{794E03CE-ED5F-4110-AD1F-86C81DE22EFC}](https://github.com/user-attachments/assets/641664a8-9b91-4417-9408-3edd098eb06b)

Then we defined the Serial0/0/0 port as the outside of the NAT network.

![{CD95A9BE-D7B0-437A-87B9-47F7FBF11DC3}](https://github.com/user-attachments/assets/dd293bf1-3a21-4be2-b770-cfa579196a67)

Finally, we created a static rule associated with the web server's private IP address and public IP address, respectively.

![{D83047C5-CE30-4F47-AEDD-E09B913A390B}](https://github.com/user-attachments/assets/1b828f3c-19aa-44a1-b90f-abcee7e14abb)

If configured correctly, you should now be able to ping the web server's private IP address of 50.0.0.1 as well as access it from a web browser.

![{33E73F12-8163-40CB-A44A-F76E66BD6932}](https://github.com/user-attachments/assets/f1670d8a-98c4-44ae-a8fd-9202fc632437)

![{AF63C108-D02D-436C-9EA8-24D40BA5F9CC}](https://github.com/user-attachments/assets/27b3174a-9c65-48be-a9b9-d8f7e5182144)