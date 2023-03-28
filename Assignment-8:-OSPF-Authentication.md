# Overview
The goal of this assignment is to configure OSPF authentication on the OSPF starter file used in lab 8.1b.
# Useful Commands and Instructions
Once OSPF has been configured on the routers, authentication can be specified to improve security posture. The password doesn’t need to be the same on all routers, it just needs to be the same for linked interfaces (i.e. Gig0/0 on Router2 must have the same password and key ID as Gig0/0 for Router3, if the two routers are connected via these interfaces). Here are the commands to configure OSPF authentication:

```
enable
```
```
config t
```
```
interface GigabitEthernet0/X
```
Where X = interface number
```
ip ospf message-digest-key X md5 [PASSWORD]
```
Where X = Key ID (any number as long as it matches it’s linked counterpart)
```
ip ospf authentication message-digest
```
Repeat the steps above for each connected interface on each router.
# Issues and Troubleshooting
There were no troubleshooting issues in this lab.
# Questions/Reflection
N/A