## What is a security group
A security group is essentially a firewall for EC2 instances. In a security group, you can allow/deny certain traffic like ssh, ICMP, and any other port.  

![Securitygroup](https://user-images.githubusercontent.com/70591825/206955050-5cf75034-0a92-4c9d-87e2-d4a35e513b3f.png)
### Source Types
Security Groups provide users with preset options for an easier and more guided setup  

![Screenshot from 2022-12-11 22-24-08](https://user-images.githubusercontent.com/70591825/206955049-d912b8f2-ec8c-4fd9-bedc-32c9123b9029.png)
## Inbound Rules
Security groups are broken up into two ways network traffic will flow, inbound and outbound. The inbound rules will define what from outside the group can connect.  

 ![Inbound_Rules](https://user-images.githubusercontent.com/70591825/206955046-c7aed711-b0e2-48ae-a107-def050c3e72f.png)
## Outbound Rules
Outbound rules are the second half, and in this section, users can define what communication gets out from the instances.  

![Outbound_rules](https://user-images.githubusercontent.com/70591825/206955048-6abb7fa1-93f2-43c4-8a74-2e45872d6830.png)

