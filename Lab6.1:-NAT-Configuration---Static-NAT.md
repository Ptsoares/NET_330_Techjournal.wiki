# Overview
The goal of this lab is to understand how Static NAT is configured.
# Useful Commands and Instructions
Here is a screenshot of the initial setup in Packet Tracer:
![image](https://user-images.githubusercontent.com/71037439/221928459-368ccbb5-eba9-4dcc-8731-a4e860c8e630.png)
 
This small network represents a Web Server using a private IP, and a small network that's acting as the internet, using public IPs. The goal is to have the web server masquerade as 50.0.0.1 from 30.0.0.2 instead of using its actual address, 10.0.0.2. In order to do this, we need to configure NAT on router 1. 
## Initial Router Configuration 
Interface configuration on Router 1:
```
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
``` 
Interface configuration on Router 0:
```
Router>enable
Router#configure terminal
Router(config)#hostname R0
R0(config)#interface fastethernet 0/0
R0(config-if)#ip address 30.0.0.1 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial 0/0/0
R0(config-if)#ip address 20.0.0.1 255.0.0.0
R0(config-if)#clock rate 64000
R0(config-if)#bandwidth 64
R0(config-if)#no shutdown
R0(config-if)#exit
```
Configure routing on both routers (NOTE THE ROUTER NUMBER IN THE COMMAND LINE):
```
R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1
R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2
```
At this point, it's a good idea to test the connectivity by pinging the router addresses from the PCs. There should be no direct route to the Web Server, so pinging the server from the PCs shouldn't work: 

![image](https://user-images.githubusercontent.com/71037439/221935556-0be21e28-02c3-49de-9ced-a40c97d293d7.png)

## Configuring Static NAT on Router 1
This consists of two steps:
1. Determine the "inside" and "outside" on the NAT interfaces
2. Create the Static NAT rule 

Determining Inside and Outside:
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
Creating the rule:
```
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```
It should now be possible to reach out to the web server using its NAT address (50.0.0.1). Below is a screenshot showing before and after static NAT is configured:
 
![image](https://user-images.githubusercontent.com/71037439/221936466-b413faf6-138f-4d31-a7ea-778e9a2e3765.png)

# Issues and Troubleshooting
There were no issues encountered in this lab!
# Questions/Reflection
N/A