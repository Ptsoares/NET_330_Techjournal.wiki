# Overview
The goal of this lab is to configure a DHCP server to assign IPs to end devices.
# Useful Commands and Instructions
## I. Find/review the subnet table created in lab 2.1
We need to set up a separate DHCP pool for each of the subnets that have been created, and for that, we'll need to reference the table that we created in lab 2.1. (I've attached a screenshot below for convenience):
 
![image](https://user-images.githubusercontent.com/71037439/216139957-a51ee8bb-0c72-461f-8fc8-b539c5a1849e.png)
## II. Configure the DHCP Server
Start by clicking on the server that was created in the last lab, navigating to the "services" tab, and selecting "DHCP" in the sidebar. Set the service to "ON". 
 
![image](https://user-images.githubusercontent.com/71037439/216147559-8542ac55-a0e7-42b6-9b36-6b5f83eda8ab.png)
The screenshot above is of the completed DHCP pools after configuration. The serverPool is a default pool, and the name cannot be changed. In this case, the serverPool pool is set up as the MGMT (VLAN 1) VLAN. I edited the default values, and then saved the configuration. Each next pool will need to be added with "Add" instead of "Save". Hitting "Save" will overwrite your current pool. In the fields provided, from top to bottom, you'll enter the VLAN name in the "Pool Name" section, the Router IP for the VLAN will be input in the "Default Gateway" entry, the DNS server will remain at default (0.0.0.0), the Start IP Address will depend directly on the size of the subnet and the number of users needed. (Ex. in a smaller subnet this number will be closer to the router address, such as .5 instead of .100 in the larger subnets.) It's **critical that the subnet mask is correlating with the proper VLAN**. The maximum number of users should be close to (I did just over by 1-5 users) the necessary hosts on each subnet. The last two sections should remain at their defaults (0.0.0.0).
  
## III. Test the DHCP server
The best way to confirm that DHCP is working as expected is to connect a machine directly to the East-Core-Switch (ex. on FE 0/4) and see if you can get a DHCP-assigned address. `ipconfig /renew` is a helpful command to run to see if the IP will populate. If it does, your DHCP is working.
## IV. Configure DHCP Relay
![image](https://user-images.githubusercontent.com/71037439/216144557-04af4435-ab07-453c-ac8b-17dbb7c0a9d0.png)
  
The image above demonstrates the commands that were run in the East-Core-Switch to configure the DHCP relay--what's happening is each VLAN is being pointed to the IP address of the DHCP server so that packets know where to go when DHCP related traffic is generated within their subnet. This is how to assign IP helper addresses.
## V. Configure Clients to use DHCP
Once the relay is complete, click into the config of each end device, under the global settings, and set the Gateway/DNS IPv4 button to "DHCP" instead of "Static". Repeat this for all of the machines. Using `ipconfig /release` followed by `ipconfig /renew` should present you with DHCP assigned addresses. At this point all of the machines should be able to ping one another.
# Issues and Troubleshooting
My only serious issue in this lab was getting the correct number of hosts available in the range that fit within the subnet and the DHCP pool--I had to do lots of tweaking in order for this to happen--for example, the MGMT/serverPool pool was close enough to the necessary users that I had to start the DHCP pool at .5.
# Questions / Reflections
N/A