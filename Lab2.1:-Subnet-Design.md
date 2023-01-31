# Summary
The goal of this lab is to emulate the construction of a network for a school--this will apply concepts including VLANs, Subnetting, Trunk ports, and basic routing on a small enterprise network. 
 
To start off, the physical environment has been organized, but wiring needs to be connected, subnets need to be created, and configurations still need to be performed. In this example, the network assigned was 10.22.0.0/16, and seven different subnets are necessary. The table below demonstrates how I broke this down:
![image](https://user-images.githubusercontent.com/71037439/215763717-3be4cee2-8491-4568-b55b-76ca8d90d6ea.png)
 
Note that the VLANs were assigned prior to the creation of this table, so the table reflects the required number of devices (and therefore the size of the subnet), which is why the VLANs are "out of order". 
 
Below is a screenshot of the Packet Tracer environment for reference:
![image](https://user-images.githubusercontent.com/71037439/215766285-f3a5cf6f-d0cd-471c-8acc-3ffd8ea15066.png)
* The Distribution Layer has two Core Switches to connect East and West
* In the Edge Layer, there are two routers in both the East and West sections, and underneath those routers are a series of end devices, including PCs, Laptops, and Lab Computers
# Useful Commands/Instructions

# Issues and Troubleshooting

# Questions/Reflection
* Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
* Commands to create VLANS on switch
* Setting access and trunk ports on switch
* Configure interfaces in "ranges"