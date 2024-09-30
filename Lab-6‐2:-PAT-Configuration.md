# Purpose
In this lab, we configured port address translation (PAT) in a network on Cisco Packet Tracer to allow PCs with private IP addresses to use 30.0.0.120 as their shared public IP address.
***
# Router Configurations
Similar to the processes in [Lab 6-1](https://github.com/AidanP017/Aidan-NET-330/wiki/Lab-6%E2%80%901:-Static-NAT-Configuration), we configured the router CLIs to set up hostnames and IP addresses. The screenshots below shows configurations for Router 1 and Router 2, respectively.

![{1B20B78A-8FCB-413F-817C-54C59B1FD4F7}](https://github.com/user-attachments/assets/365e8858-3a44-490c-8bd1-3bb9c289003c)

![{0C4F9E3E-A65F-4F63-A526-1B27F5AD66BF}](https://github.com/user-attachments/assets/c98014fe-be3a-4c74-a9a8-bb1c1bc43480)

Then on Router 1, we set the default route to Router 2.

![{9455772F-AE25-40C1-B40F-22763299F8B0}](https://github.com/user-attachments/assets/26ca1d8d-10d5-45cf-ad7f-224907d4bf2f)

No connectivity should be established as of yet so pinging 20.0.0.2 from one of the PCs should not return results.

![{E24EDF2D-AAFE-472C-85C8-C6B78F0C802F}](https://github.com/user-attachments/assets/b29a063e-57ab-4cd7-9b8a-a3df906e798b)
***
