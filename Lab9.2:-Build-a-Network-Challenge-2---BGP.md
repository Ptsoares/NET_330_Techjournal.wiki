# Overview
The goal of this lab is to continue with our work on the larger network that began in Lab 9.1. This lab will primarily focus on utilizing BGP to establish connectivity in the broader network beyond the Foster 202 segment that we configured earlier.
# Useful Commands and Instructions
Step 1 in this process was to go through the routers and laptops and assign IPs to the necessary interfaces, and ensure that the interfaces were turned on. Once this was complete, the network looked like this:
 
![image](https://user-images.githubusercontent.com/71037439/229937781-a44b37a9-8d9e-4fae-8ffd-569d750afc2e.png)
 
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
# Issues and Troubleshooting

# Questions/Reflections
