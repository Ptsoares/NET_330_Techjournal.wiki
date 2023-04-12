# Overview
The goal of this lab is to configure Standard and Extended ACLs using Cisco Packet Tracer.
# Useful Commands and Instructions
There are two types of ACLs: Standard and Extended. Here are two examples of how to utilize this:
## Standard ACLs
Before we can configure ACLs on a router, we need to specify the type in the global settings (after `enable` and `config t`).
```
ip access-list standard [ACCESS_GROUP]
```
Once this is done, we can introduce some ACL rules--for example, the command below is intended to block a range of IPs, with the network address coming first, and the wildcard subnet mask following. `permit any` is specified at the bottom, because traffic is denied by default--we wanted to allow other traffic, but block this specific address instead.
```
deny 192.168.11.0 0.0.0.255
permit any
```
From here, you'll need to specify the interface that you want the ACL to be applied on--according to Cisco, best practice is to configure standard ACLs as close to the target as possible (remember what direction is in/out):
```
interface Serial0/0/0
```
Now that we're in the interface we want to use, we must specify the access-group, use whichever name you gave the group, and then specify in/out.
```
 ip access-group [ACCESS_GROUP] in

```
## Extended ACLs
Extended ACLs are more complex because they can involve higher layers of technology, and filter out information such as ports:
```
ip access-list extended [ACCESS_GROUP]
```
Once again, we can apply different rules to facilitate proper traffic flow. Notice that `tcp` is specified, and so it host. When permitting IPs using the extended ACLs, `any` is written twice in this resource--I'm still trying to discern if this is necessary.
```
deny tcp 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
```
Navigate to the proper interface again:
```
interface Serial0/0/0
```
```
ip access-group [ACCESS_GROUP] out
```
Here are some helpful examples/points of reference for future use:
 
![image](https://user-images.githubusercontent.com/71037439/231344844-eb3a2676-457e-421d-8650-2f4fd9845a8f.png)
 
![image](https://user-images.githubusercontent.com/71037439/231344894-31303318-d599-43fe-b362-055afad5021b.png)

# Issues and Troubleshooting
I ran into some strange roadblocks in this lab. I found that for the most part, the ACLs became somewhat intuitive, and I could navigate most content with relative ease. I struggled, however, with some more detailed aspects such as how/if I could add multiple access groups to the same interface/direction. I also haven't yet determined how to focus on the port numbers and not necessarily the IP addresses--blocking all traffic except for the internet proved difficult as a result.
# Questions/Reflection
N/A