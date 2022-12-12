# Creating a routing table
![image](https://user-images.githubusercontent.com/70591825/201546499-9de25dc1-c129-41f0-a27f-b773bffbec9c.png)  
- On the VPC dashboard tab, there will be a Route Tables Option, select that to continue    
![image](https://user-images.githubusercontent.com/70591825/201546522-436094ca-a776-4cb3-ba3e-1b0a3d2d3763.png)      
- After you are there, select "Create route table"  
![image](https://user-images.githubusercontent.com/70591825/201546555-e8b6642c-341a-469c-ad0d-388547236484.png)    
- Give the routing table a name, in this step, I am creating a private route table.   
![image](https://user-images.githubusercontent.com/70591825/201546568-fc66ace1-830c-4bad-be4b-74f746a3bd39.png)    
- Assign it to the proper VPC, for this example, we are using cyber.aws-vpc  
- Once this is done, select "Create route table"  
## Associate the routing table with the proper subnet  
Once the routing table is created, we are able to associate it with the Subnet we want. For this example, we are creating a private route, so we will want to attach it to the private subnet.
1. Select Subenet associations  
![image](https://user-images.githubusercontent.com/70591825/201546670-d31394c0-e19c-4083-852b-2c0af9c9d075.png)   
2. Create a Subnet Association
![image](https://user-images.githubusercontent.com/70591825/201546691-8fd4be08-8123-462e-91b0-be6a942cd26c.png)  
3. Select the private subnet
![image](https://user-images.githubusercontent.com/70591825/201546727-10e7574b-2668-4e58-8bef-e75a53e81035.png)    
4. Save the association and check that it is listed after!
![image](https://user-images.githubusercontent.com/70591825/201546739-3d81c832-6883-4146-8a28-59c9368663bb.png)  
## Create an internet gateway  
![image](https://user-images.githubusercontent.com/70591825/201546877-eb0b78a8-e6a2-416c-911a-fa5b4569f6e4.png)  
- Name the gateway and select Create  
![image](https://user-images.githubusercontent.com/70591825/201546911-52aff535-931f-4e26-af7d-af849e1546aa.png)  
- Under the actions attach the new Internet Gateway to the VPC  
![image](https://user-images.githubusercontent.com/70591825/201546928-2da88634-a230-4271-926e-bcf6e61034b5.png)  

## Edit Routes
We will connect an Internet Gateway to the public subnet for this example.
![image](https://user-images.githubusercontent.com/70591825/201547030-b08d68e3-ec8b-44a4-a05c-904fed0cf1c0.png)  
- Select Add Route
![image](https://user-images.githubusercontent.com/70591825/201547061-326aa0aa-5ecc-4fd0-9174-7fea40df371d.png)  
- Select 0.0.0.0/0 so that all traffic from this subnet can reach the internet gateway.  
![image](https://user-images.githubusercontent.com/70591825/201547084-995a3f36-af15-4de6-90d2-5ddedad10a3c.png)  
- Select the Internet gateway created in the previous step and save the changes.  
![image](https://user-images.githubusercontent.com/70591825/201547157-fe4f5b66-98a8-4d2b-800c-f46eca1386d9.png)  
As you can see the new route has been created.  

## Create a NAT Gateway
![image](https://user-images.githubusercontent.com/70591825/206947065-534a93d3-ca8c-49eb-ad6b-fb38c6c22502.png)  
![image](https://user-images.githubusercontent.com/70591825/206947086-9a117ea3-cf61-41ae-a212-2d37bbdbce7b.png)  
![image](https://user-images.githubusercontent.com/70591825/206947200-03aa95cb-0b9f-441a-ae9c-443a5fcd5c33.png)




