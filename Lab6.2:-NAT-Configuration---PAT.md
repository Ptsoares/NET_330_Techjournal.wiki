# Overview
The goal of this lab is to learn how to configure PAT (Port Address Translation). This technique is utilized often in networking because there are numerous private IPs and typically there are only a handful of public IPs available--in order to work with this sort of setup, port address translation is necessary.
# Useful Commands and Instructions
In the context of this lab, our goal is to have a small network of hosts with private IPs all share the same public IP. The environment is shown below in a screenshot: 
 
![image](https://user-images.githubusercontent.com/71037439/221940985-7b5cb19e-8cb4-4de9-986f-0d9436e32e87.png)
 
We want the private network to use 30.0.0.120. In order to achieve this, we must first configure router 1 as the NAT device. 
 
Start by configuring interfaces and then routing:
Router 1:
```
Router>enable
Router#configure terminal
Router(config)#hostname Router1
Router1(config)#interface fastethernet 0/0
Router1(config-if)#ip address 192.168.0.1 255.255.255.0
Router1(config-if)#no shutdown
Router1(config-if)#exit
Router1(config)#interface serial 0/0/0
Router1(config-if)#ip address 30.0.0.1 255.0.0.0
Router1(config-if)#no shutdown
Router1(config-if)#exit
```
Router 2:
```
Router>enable
Router#configure terminal
Router(config)#hostname Router2
Router2(config)#interface fastethernet 0/0
Router2(config-if)#ip address 20.0.0.1 255.0.0.0
Router2(config-if)#no shutdown
Router2(config-if)#exit
Router2(config)#interface serial 0/0/0
Router2(config-if)#ip address 30.0.0.2 255.0.0.0
Router2(config-if)#no shutdown
Router2(config-if)#exit
```
Router 1:
```
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```
This router configuration will set the default route of router 1 to router 2. 
 
At this point, there are no external connections possible from the PCs. 
## Configuring PAT
Like with Static NAT, we must first define "inside" and "outside" interfaces on the router that will perform NAT (Router1):
```
Router1(config)#interface fastEthernet 0/0
Router1(config-if)#ip nat inside
Router1(config-if)#exit
Router1(config)#interface serial 0/0/0
Router1(config-if)#ip nat outside
Router1(config-if)#exit
```
PAT involves the creation of an address pool--in this case, there's only one address we want to use so that IP is repeated. If you wanted a longer range, the second IP (another, different IP) would represent the end of the pool instead. Note that this pool is named "test" but you can name it according to your own convention:
```
Router1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```
Once the address pool has been created, it's time to create the access list. This determines what internal IPs can use the public IP:
```
Router1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
``` 
Note the "inverted" netmask--this means that the last full octet range of IPs can be used in this address. 

Finally, create the rule that allows these two elements to be utilized:
```
Router1(config)#ip nat inside source list 1 pool test overload
```
This command instructs the router that the access list specified can be translated to the PAT IP address(es) specified in the pool "test" when moving from the "inside" to the "outside". `Overload` specifies that the IP can be used by almost all the ports, or ~64K, meaning ~64K different IPs could share the same public IP. 
 
At this point, PAT should be working, and it should be possible to connect to the web server from the PCs. 
 
On the NAT router, you can show the NAT table by running the following command:
```
Router1#show ip nat translations
```
# Issues and Troubleshooting
The only issue I faced in this lab was that I got my "inside" and "outside" interfaces mixed up. When accessing the web server wasn't working, I used `do show run` on Router1 to check the configuration. Everything else looked correct, but I noticed that the command I'd run in reference to the source list seemed backward relative to what I'd set "inside" and "outside" interfaces as. Once I swapped the interface roles, the connection worked as expected. Packet Tracer simulation came in handy for troubleshooting, since I used ping tests and DHCP requests to see where packets were failing, which helped identify what machines needed to be reconfigured/added to. The simulation mode also has a series of filters to control what traffic is seen, such as ICMP packets.
# Questions / Reflection
N/A