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
## Part 1. Adding VLANs to router databases
Step one is to set up the VLANs so that we can segment our network for greater security. In each router, this is the process for adding VLANs to the database: 
 
Select "Enter/Return"
```
enable
```
```
configure terminal
```
```
vlan [VLAN_NUM]
```
```
name [VLAN_NAME]
``` 
To remove a VLAN from the database (ex. a mistake was made):
```
no vlan [VLAN_NUM]
```
In this lab:
* VLANs **100** (FacStaff) and **110** (Student) need to be added to all of the routers
* VLAN **130** (Lab1) needs to be added to East-02 switch only
* VLAN **140** (Lab2) needs to be added to West-02 switch only
## Part 2. Assigning VLANs to Ports
In order to assign VLANs to ports, you first need to specify the port (assuming you're already in config mode):
```
interface FastEthernet0/[NUM]
```
Then specify the VLAN number (make sure it's already in the database):
```
switchport access vlan [VLAN_NUM]
```
```
exit
``` 
A note from the professor on making this process faster (because the commands above won't scale well):
```
(config)interface range FastEthernet 0/[PORT_START]-[PORT_END]
```
The command above lets you configure multiple ports at one time.
```
(config-if-range)switchport access vlan [VLAN_NUM]
```
The command above defines the vlan for all ports in the range.
In this lab:
* All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
* All edge switches assigned VLAN 110 (Student) on ports 13-20
* East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
* West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24
## Part 3. Configuring End Devices and connecting them to switches
Now that the routers have their VLANs set up, we'll apply them on the end devices. Reference the table above for the different VLANs and their respective subnets:
* If the network is of a reasonable size, I recommend creating a table beforehand of each end device, checking your IPs, netmasks, etc. so that the configuration process goes smoothly. For example:
![image](https://user-images.githubusercontent.com/71037439/215777148-650c7767-4987-416f-9e99-ce160857bcbc.png)
 
Pay close attention to the netmask, and make sure not to accidentally assign your router IP when setting IPs for devices. 

When connecting the end devices to the switches, make sure to check what ports are assigned to which VLANs, it's critical that the end devices are plugged into a port that corresponds with their VLAN (See the table above and the bullet points at the end of part 2). 
 
At this point you should be able to ping other devices (in the same VLAN) that are connected to the same switch, but nothing else.
## Part 4. Configure Trunking
This part of the network configuration involves setting up the trunk ports on the core switches and the edge switches. 
 
Start by adding the VLANs to the VLAN database on each core switch (see the relevant commands above in part 1).
  
To make a port a trunk port on the core switches, run:
```
switchport trunk encapsulation dotlq
```
```
switchport mode trunk
```
```
switchport trunk allowed vlan add [VLAN_NUM]
```
For the edge switches you can just run:
```
switchport mode trunk
```
```
switchport trunk allowed vlan add [VLAN_NUM]
```
In case you need to remove any VLANs:
```
switchport trunk allowed vlan remove [VLAN_NUM]
```
In this lab:
* VLANs include 100, 110, 130, and 140 on the core switches
* Trunk ports for FE 0/1 and FE 0/2 on the core switches
* Trunk ports for FE 0/1 on the edge switches 
 
## Part 5. Connecting Edge Switches to Core
Now that the switches are configured with Trunk ports, it's time to connect them with cross-over cables.
 
At this point you should be able to ping other systems on different switches that are on the same VLAN (same core switch).
## Part 6. Enable Routing
At this point the core switches are connected to the switches on their side of the network. We're going to configure the East core switch as a router, adding the gateway IPs for each subnet to correspond with the proper VLAN:
```
(config)ip routing
```
The command above will turn routing for the multilayer switch.
```
(config)interface vlan [VLAN_NUM]
```
Run the command above to enter into the vlan interface config mode.
```
(config-if)ip address [ROUTER_IP] [NETMASK]
```
The command above will set the router IP for the associated VLAN on a routing switch. 

NOTE: These commands only need to be set on the router-switch acting as the gateway for the VLAN (so in this case, just the EAST wing, not the WEST)
 
Once this is set up you should be able to ping different systems on different VLANs in the EAST wing.
## Part 7. Configure East-West Trunk
Now, configure the "gigabit ethernet" port 0/1 on each of the core switches as a trunk port for the VLANs (as seen in the earlier part of the lab). Connect these ports with a cross-over cable.

At this point you should be able to ping any device from any other device in the network.
# Issues and Troubleshooting
I didn't have any major troubleshooting issues during this lab, I just had to triple-check IPs as I went so that configurations were correct. I remembered that in Packet Tracer the first ping request or two after a major config adjustment doesn't go through, so everything worked as intended with a little time.
# Questions/Reflection
What are three terms from this lab that you explored further?
### Trunk Port
* A trunk port is a connection between switches that allows for multiple flows of data (for multiple VLANs)
 
Source: https://www.techopedia.com/definition/27008/trunk-port
### Twisted Pair Cable
* "straight-through cables are used for dissimilar devices and crossover cables are used for similar devices"
 
Source: https://www.bridgeheadit.com/straight-through-vs-crossover-cables-whats-the-difference/
### Multilayer Switch
* "The major difference between the packet switching operation of a router and that of a layer 3 switch is the actual implementation. In general-purpose routers, packet switching is usually implemented in software that runs on a microprocessor, whereas a layer 3 switch performs the same operation using dedicated application-specific integrated circuit (ASIC) hardware."
 
Source: https://www.networxsecurity.org/members-area/glossary/m/multilayer-switch.html