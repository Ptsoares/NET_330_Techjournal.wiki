# Summary
The goal of this lab is to build upon the Packet Tracer file from last week and ensure that the VLANs are set up properly with the new server that we're adding.
# Useful Commands and Instructions
Start by opening the existing Packet Tracer file. Once open, add a generic server from the "end devices" section at the bottom of the application. 
 
Click and drag the generic server to the left of the East-Core-Switch-01, and then rename the server to DHCP-01. Configure the IP address and gateway to reflect the MGMT subnet information from the table used in [Lab 2.1](https://github.com/Ptsoares/NET_330_Techjournal/wiki/Lab2.1:-Subnet-Design).  
 
Also referencing [Lab 2.1](https://github.com/Ptsoares/NET_330_Techjournal/wiki/Lab2.1:-Subnet-Design), set FE 0/3 as an access port running on VLAN 1 (this should already be set to that as default, but it's good to double check first). 

In the East-Core-Switch, run the following commands to set up VLAN 1 with the proper address, and ensure you specify no shutdown. VLAN 1 is disabled by default, so it must be turned on using this command.
```
interface vlan 1
```
```
ip address [ROUTER_IP] [SUBNET_MASK]
```
```
no shutdown
```

Now use a straight-through cable to connect the Server's FE 0 port to the East-Core-Switch FE 0/3 port, and wait for the connection to turn green. You should now be able to ping the router and other IPs on the network.
# Issues and Troubleshooting
At first I wasn't sure how to set the VLAN since it already showed VLAN 1, but it ended up working once the `no shutdown` command was issued, as it's set up for VLAN 1 on an access port by default.
# Questions / Reflection
N/A