# Overview
The goal of this lab is to use Packet Tracer to construct a small enterprise network
# Useful Commands and Instructions
## Configuring Auto File Backup
One of the downfalls of Packet Tracer is that it doesn't save automatically unless you configure it to do so. Here's how:
1. Open a new instance and navigate to the "Options" tab in the upper left-hand corner of the window
2. Select "Preferences" from the dropdown menu
3. Navigate to the "Miscellaneous" tab in the "Preferences" window
4. Under the "General" section, change the "Auto File Backup Interval" from "OFF" to "1 Min" (Or whichever interval you consider appropriate
5. Make sure to save the Packet Tracer file after setting this to start automatically backing up the file
## Show interfaces in Packet Tracer
![image](https://user-images.githubusercontent.com/71037439/220732208-a4f4e761-3537-4924-87a2-ef5fc3bd99e5.png)

## Network Design
It's best to design the network before you get too far into the configuration in order to spot potential issues early on--it's not fun to go back through existing configurations and make changes retroactively!
 
Networks were assigned to the class based on the workstation being used. In my case, that means my network is **10.16.0.0/8**, based on the hostname: 
 
![image](https://user-images.githubusercontent.com/71037439/220493364-b1347184-a682-4db0-b8b4-bfe390ec50c9.png)
  
### Subnet Table
Now that our network address is settled, it's time to make a subnet table. Here's the network requirements: 
Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)
* "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)
* "Visitor" VLAN used by patients and guests (300 IP's)
* "Office" VLAN used for administrative staff (300 IP's)
* "Counseling" VLAN used by mental health practice (150 IPs)
Here's a screenshot of the subnet table I created:
 
![image](https://user-images.githubusercontent.com/71037439/220499255-5237a8a9-1120-467b-9b95-62301406c998.png)
 
### Building the network in Packet Tracer
With our network address and subnet table complete, we can move on to the setup of "physical" hardware within the Packet Tracer environment:
 
![image](https://user-images.githubusercontent.com/71037439/220504965-311764a9-34b9-4133-a242-fc2c314c7dc1.png)
## Configuring the network
### Configure Hospital Router
Add VLANs: 

![image](https://user-images.githubusercontent.com/71037439/220746362-ecf96916-fa49-4d54-b08d-aa4d393b394c.png)
 
Configure IPs to VLANs: 

![image](https://user-images.githubusercontent.com/71037439/220746989-4245ea57-f384-4cb8-9b6a-107bceff1aa9.png)
 
Add trunk ports for the North/South sides:
```
interface FastEthernet0/1
 switchport trunk allowed vlan 1-1001
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface FastEthernet0/3
 switchport access vlan 140
 switchport trunk encapsulation dot1q
 switchport mode trunk
```
### Configure North-Core Switch

### Configure North-Wing Edge Switch

### Configure Data-Center-Core Switch

### Configure the DHCP Server
 
IP Helper Addresses (Data-Center-Core and Hospital Router):
```
interface Vlan1
 ip address 10.16.7.1 255.255.255.0
 ip helper-address 10.16.7.3
!
interface Vlan110
 mac-address 0060.706e.4001
 ip address 10.16.0.1 255.255.254.0
 ip helper-address 10.16.7.3
!
interface Vlan120
 mac-address 0060.706e.4002
 ip address 10.16.2.1 255.255.254.0
 ip helper-address 10.16.7.3
!
interface Vlan130
 mac-address 0060.706e.4004
 ip address 10.16.4.1 255.255.254.0
 ip helper-address 10.16.7.3
!
interface Vlan140
 mac-address 0060.706e.4005
 ip address 10.16.6.1 255.255.255.0
 ip helper-address 10.16.7.3
```

### Configure Clients in North-Wing Edge

### Configure DNS

The other server will be used for DNS. Like DHCP, turn on the service, and use the interface to add A records for each of the servers now in the network (ns.[BOX].com and dhcp.[BOX].com, respectively)
 
![image](https://user-images.githubusercontent.com/71037439/220521578-1581ec86-6868-4594-bf4f-ffb903798225.png) 

The DNS server address can now be added to the DHCP server settings:
 
![image](https://user-images.githubusercontent.com/71037439/220521393-3d0fc1f7-55a5-4379-a2b1-ff4f757eae34.png)


# Issues and Troubleshooting

# Questions/Reflection
