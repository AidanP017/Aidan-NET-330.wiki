# Purpose
In this lab, we used Cisco Packet Tracer to practice using standard and extended named access lists in a workspace.
***
# Creation of the Standard ACL on R3
To start, we created a standard Access Control List (ACL) on the R3 router. This ACL will be applied inbound and block traffic from the 192.168.11.0/24 network from accessing local networks on the R3 router.

On R3, create the standard ACL as follows:

![image](https://github.com/user-attachments/assets/745a4e60-ad22-4d80-a306-3b59471d3c6a)

In the screenshot above, a standard ACL named **STND-1** is created. It is also configured to deny any packets with a source address of 192.168.11.0/24 but permit all other traffic.

Then, we applied the ACL as a filter on packets entering R3 through the serial port of 0/0/0. Since this ACL is being applied for inbound, the word **in** will be specified at the end of the below command.

![image](https://github.com/user-attachments/assets/2478b92f-fb3d-445c-a3d5-355ec4122867)

If configured successfully, it should not be possible to ping PC5 from PC3 due to the ACL blocking traffic from the 192.168.11.0/24 network.

![image](https://github.com/user-attachments/assets/5739ab54-40b7-447d-8eca-e81238c5cfb7)

Save the configuration on R3 before moving on.

![image](https://github.com/user-attachments/assets/49a586f3-db12-41de-88eb-071ab7847c54)
***
