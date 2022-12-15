## Metrics
Go to metrics, all metrics.  
![image](https://user-images.githubusercontent.com/70591825/207983395-584c2792-97a0-4d3a-9ae0-75e5130da22d.png)  
Select EC2  
![image](https://user-images.githubusercontent.com/70591825/207983499-2f8fb6c7-6cf7-4bb9-90db-aeecd74ce45f.png)  
Per-Instance Metrics  
![image](https://user-images.githubusercontent.com/70591825/207983551-7fcf5d71-5c58-4a9e-aa31-4d6fb718842a.png)  
Select a Metric, as well as, you instances you want to monitor  
![image](https://user-images.githubusercontent.com/70591825/207983798-37d6fd12-3ae7-4f9a-b4bb-6715e4802058.png)  
![image](https://user-images.githubusercontent.com/70591825/207983822-ae86108b-af11-4261-9231-bbbe42a59282.png)  

# Creating a dashboard
Go to cloudwatch, dashboard, create a dashboard
![image](https://user-images.githubusercontent.com/70591825/207984993-3f611604-567d-484a-8131-191d838fa27c.png)
Select a name for the dashboard  
![image](https://user-images.githubusercontent.com/70591825/207984968-6bc6c3e1-9e97-46b8-8836-ebb630d4de10.png)     
Select widgets for the dashboard    
![image](https://user-images.githubusercontent.com/70591825/207985025-bf1c8754-72ce-4c59-9937-e089d2dd3827.png)  
These can be added anytime by the plus on the right side of the dashboard
![image](https://user-images.githubusercontent.com/70591825/207985131-d1f97254-6ac9-43dc-903d-293dfeabe9a4.png)




## Select a metric
![image](https://user-images.githubusercontent.com/70591825/207984715-5268bc50-948c-4254-bf30-f39060843f2f.png)
## From
In this section, you can select a specific tag or property of resources. For this case, we are using the Instance ID   
![image](https://user-images.githubusercontent.com/70591825/207984872-5e0b7c18-7abf-4918-b3ec-662186c416c2.png)  


# Creating Alarms
1. Go to your Amazon EC2 console 
2. In the navigation pane, choose Instances.
3. Select the instance and choose Actions, Monitoring and Troubleshoot, Manage CloudWatch alarms. 
![image](https://user-images.githubusercontent.com/70591825/207987952-6d4225ef-ca7e-4d70-8c95-3928925ad4b9.png)    
4. On the Manage CloudWatch alarms detail page, under Add or edit alarm, select Create a new alarm.
![image](https://user-images.githubusercontent.com/70591825/207988069-3110e3b9-deb4-478e-a0a9-2bbd9d3c3430.png)    
5. Toggle off the Alarm Notification and ALarm action for the final but these are useful for either sending a mesage if an alarm is triggered or to take an action if an alarm is triggered  
![image](https://user-images.githubusercontent.com/70591825/207988172-0cf84aef-38c2-4953-9f5e-8226f4e44781.png)  
6. Set an Alarm Threshold to determine when an alarm should go off
![image](https://user-images.githubusercontent.com/70591825/207988333-ed794402-1a24-4a8c-bddf-bce49228740f.png)
7. Create the alarm
![image](https://user-images.githubusercontent.com/70591825/207988458-3997c69e-7698-4ee4-9583-9a893d9cbaaf.png)
8. View alarms





