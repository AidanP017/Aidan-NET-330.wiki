### Purpose
In this lab, we created a basic network in Cisco Packet Tracer as a review of practice.
***
### Establishing Connections
To start, the following network was created in Packet Tracer. Straight-through cables were used to connect the Foster laptop and Skiff server to switches, and connect the switches to the router.

![image](https://github.com/user-attachments/assets/0c75ef8b-adfb-4ccd-857d-986e246e5c96)

The Foster laptop was set up with the following IP information:

![image](https://github.com/user-attachments/assets/eead2bac-dbde-43f1-965f-6a4f821712e1)

Meanwhile, the Skiff server was set up with the following IP information:

![image](https://github.com/user-attachments/assets/6c186e50-2fa0-43c4-8cb4-3cf2b4fc2c0e)

The CNCS router was configured with the Foster and Skiff subnets on ports FastEthernet0/0 and 0/1, respectively.

![image](https://github.com/user-attachments/assets/6d7a696e-e3a4-44f4-8354-64cb38481271)

![image](https://github.com/user-attachments/assets/d9a53fb8-9b35-432e-82df-da966a1c34fd)

To ensure that proper connectivity was established, the Skiff server was pinged from the Foster laptop.

![image](https://github.com/user-attachments/assets/c726ce68-de3e-4dda-aa44-c4bca6488e51)
***
### Traffic Analysis
To better understand how packet traffic operates across the network, we analyzed the traffic in simulation mode that was initiated by sending a request from the Foster laptop's web browser to the IP address of the Skiff server.

![image](https://github.com/user-attachments/assets/7d0a150d-cf93-4e7e-b82d-7d01703a6c50)

Using the simulation mode controls, packets were monitored hop by hop across the network. Afterward, we located an HTTP packet that arrived at the Skiff server and viewed its contents.

![image](https://github.com/user-attachments/assets/c61d9afe-2506-4c0d-84e0-7f08ad165856)
***
### Saving Router Configurations
The last practice that was reviewed was saving the existing router configurations in the event that the router was disabled.

Back in real-time mode, we navigated to the Config tab for the CNCS router and saved the NVRAM.

![image](https://github.com/user-attachments/assets/f7f85a96-5786-45d7-a4ac-8d62736b69ce)

After restarting the router in the Physical tab, we fast forwarded the network to reestablish the links and checked the router configurations to verify that the IP information was still there.