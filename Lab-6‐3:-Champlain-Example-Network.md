# Purpose
In this lab, we used Cisco Packet Tracer to implement NAT for Champlain and its CNCS labs.
***
# IP Configuration
First, we configured IP addresses and gateways for all of the PCs and servers on the network. We started with the Foster and Skiff PCs.

Foster PCs 1 and 2 were configured IP addresses of 192.168.3.2 and 192.168.3.3, respectively, as well as configured with the default gateway of 192.168.3.1.

Skiff PCs 1 and 2 were configured IP addresses of 192.168.1.2 and 192.168.1.3, respectively, as well as configured with the default gateway of 192.168.1.1.

For the Ireland servers, the internal server and the pub web server were configured IP addresses of 192.168.7.2 and 192.168.7.3, respectively, as well as configured with the default gateway of 192.168.7.1.
***
# PAT Configuration
Next, we configured PAT on the CC Border Router to allow Foster and Skiff PCs to ping the BT server. [Lab 6-2](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-6%E2%80%902:-PAT-Configuration) on PAT configuration will be a helpful reference here.

To start, we defined the FastEthernet0/0 (192.168.100.1) and FastEthernet0/1 (219.93.144.1) ports as the inside and outside of the NAT network, respectively.

![{EDA85DDE-24CF-4854-889B-600C0C9C4E36}](https://github.com/user-attachments/assets/ac78bc47-1698-4bbe-bfb5-c4b276c0efc6)

Then we created an address pool called **pat** that would be used by the Foster and Skiff PCs as public IP addresses. In this case, the IP address included in the pool was 219.93.144.120.

![{E572D96E-D3CC-4A31-BF71-367A83DB1AA4}](https://github.com/user-attachments/assets/463a164d-317a-4a33-8764-607c29ff33be)

For the address pool, we created an access-list for the internal IPs that would be allowed to use the public IP of 219.93.144.120. In other words, the Foster and Skiff PCs.

![{38D60456-772B-463B-961D-503F502D3205}](https://github.com/user-attachments/assets/e2977bb1-f371-4f24-8361-6cd04e949aec)

Lastly, we assigned the address pool and the access rule to the interfaces with an NAT statement which would translate the IPs of the Foster and Skiff PCs to 219.93.144.120 when they go from inside to outside of the network.

![{9AED6CCE-46E0-40AF-8407-A17E2B4E0280}](https://github.com/user-attachments/assets/426e09c9-7ebc-4911-a645-efa8c971e17f)

If configured correctly, the Foster and Skiff PCs should be able to ping the BT server.

![{F0B79E92-C1EA-4F00-A241-BF081F1D3051}](https://github.com/user-attachments/assets/5b87cc40-384d-4b00-a484-eac8e02daa3b)

At the same time, running the command ```show ip nat translations``` on the CC Border Router should display the working NAT in a table format.

![{E096D49C-B350-4BD9-A1DC-F048643E0C7A}](https://github.com/user-attachments/assets/1485f7a8-1368-4de2-b327-3c733e6afcda)

In addition, we used the command ```copy run start``` to save these configuration changes so they would not be lost when closing the file.

![{0323CF1C-DA92-40D0-8255-4539EDC2B8DE}](https://github.com/user-attachments/assets/57bd963f-7639-49de-8192-d41633b3e7cb)
***
# Static NAT Configuration
After this, we configured static NAT on the CC Border Router to allow the BT server to access the Ireland public web server. [Lab 6-1](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-6%E2%80%901:-Static-NAT-Configuration) on static NAT configuration will be a helpful reference here.

First, we defined the FastEthernet0/1 (219.93.144.1) and FastEthernet0/0 (192.168.100.1) ports as the inside and outside of the NAT network, respectively.

![{F85CD17C-5BC8-4C54-9813-5B69E4713696}](https://github.com/user-attachments/assets/b05747b3-ac20-4c19-ad60-b0d6f2c67666)

Then we created a static rule associated with the web server's private IP address and public IP address, respectively.

![{5849505C-F207-4DF7-96E4-CB5561EBCB06}](https://github.com/user-attachments/assets/1bf08d83-e7d5-4758-9afe-8dbf4f32496a)

If configured correctly, it should now be possible to ping the web server's private IP address of 219.93.144.121.

![{9B20E434-A9EA-43A7-ADC9-F947C600AD44}](https://github.com/user-attachments/assets/1ded637a-e7cd-4587-9b10-4504f5b8d164)
***
# Troubleshooting
One specific issue occurred with the static NAT configuration that prevented me from pinging the Ireland public web server from the BT server. For all of my pings, I attempted PDUs between the two servers and received **Failed** statuses. However, by repeating the pings in the command prompt of the BT server, I was eventually able to get successful results. This might have been a networking issue that did not allow me to send PDUs between the two servers when performing pings, however this workaround allowed me to get the results I was looking for.

On a different note, I also had a number of extra access rules in my ```show ip nat translations``` table due to attempting to configure multiple access rules in response to my situation with the first issue. Although these additional access rules did not prevent me from pinging the two servers or interfere with my static NAT configuration, I removed each of them with the ```no <IP_NAT_Rule_Goes_Here>``` command in the config terminal of the CC Border Router to clean things up.