# Overview
The goal of this lab is to continue with our work on the larger network that began in Lab 9.1. This lab will primarily focus on utilizing BGP to establish connectivity in the broader network beyond the Foster 202 segment that we configured earlier.
# Useful Commands and Instructions
Step 1 in this process was to go through the routers and laptops and assign IPs to the necessary interfaces, and ensure that the interfaces were turned on. Once this was complete, the network looked like this:
 
![image](https://user-images.githubusercontent.com/71037439/229937781-a44b37a9-8d9e-4fae-8ffd-569d750afc2e.png)
  
**Note that in the screenshot above I'd forgotten to turn on the interface connecting BTV router to the Vermont ISP router** 

There are some issues at the link between the BTV router and the ISP--in order to fix that we have a couple of configurations to do: 
 
To send the default route to others in the area:
```
enable
```
```
config t
```
```
router ospf 1
```
```
default-information originate
```
To advertise all of the Foster 202 routes (Still on BTV router):
```
router bgp 3033
```
```
redistribute ospf 1
```
In order to get BGP working on the external networks, we need to pay close attention to using the proper autonomous system numbers (AS numbers), and also bear in mind the importance of only assigning networks to one router, there cannot be overlap. Below I've attached the configs for each of the routers and their corresponding `sh ip route` output:
 
## Pacific ISP 
![image](https://user-images.githubusercontent.com/71037439/230179483-1f0ca977-8505-4df6-a495-e9f66eb3c742.png)
 
![image](https://user-images.githubusercontent.com/71037439/230177261-e723313e-17bf-4c58-8c6a-6d02623e8882.png)
 
## Vermont ISP 
![image](https://user-images.githubusercontent.com/71037439/230179669-730c4e98-e32f-490c-9edc-b3ed57721a65.png)

![image](https://user-images.githubusercontent.com/71037439/230177461-47de9465-6386-4b90-a3d3-2c110902f487.png)

## BTV-Router 
![image](https://user-images.githubusercontent.com/71037439/230179938-b4bb71cb-3e31-448f-a958-5fe69f953e9e.png)

![image](https://user-images.githubusercontent.com/71037439/230177645-e12a56b2-1f8d-44b1-aaa7-bf4d2a8045f9.png)
 
## Partner Co 
![image](https://user-images.githubusercontent.com/71037439/230179028-c5172dd0-5906-446a-a1f5-18124b24ea57.png)

![image](https://user-images.githubusercontent.com/71037439/230178748-ca364a6c-dbb6-47fb-a321-7eef8a0e5f1c.png)

## Customer Co 
![image](https://user-images.githubusercontent.com/71037439/230179322-536fdcec-4727-445d-bd63-5c4a19559d7f.png)

![image](https://user-images.githubusercontent.com/71037439/230178486-f858a1db-45bc-4f92-a3fa-f0ec68561f65.png)

# Issues and Troubleshooting
The major problems I faced included some very small misconfigurations that impacted connectivity--the first issue was that I hadn't established an address on one of the interfaces, and on the two workstations I had the wrong subnet mask. 
# Questions/Reflections
This lab was incredibly beneficial regarding integrating BGP and OSPF so that the interior network and exterior network can communicate.