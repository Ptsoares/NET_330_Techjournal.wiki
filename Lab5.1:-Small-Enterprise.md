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
Make sure to set up trunk ports as well as add the VLANs to the switch.
```
interface GigabitEthernet0/1
 switchport mode trunk
!
interface GigabitEthernet0/2
 switchport mode trunk
!
interface Vlan1
 no ip address
 shutdown
``` 
![image](https://user-images.githubusercontent.com/71037439/220750099-99f81922-8b62-40d9-8a98-087df4787bcf.png)

### Configure North-Wing Edge Switch
When working with the Core switches, make sure to add specific VLANs to port ranges, so that when devices are connected using DHCP, they're assigned the proper address that correlates with their VLAN: 

![image](https://user-images.githubusercontent.com/71037439/220750599-2240e044-3c1d-4750-8a60-8b69a15fbed7.png)
 
Make sure to add the VLANs to the VLAN database as well.
### Configure Data-Center-Core Switch 
Make sure that VLAN 1 (or whichever VLAN the DHCP and other management devices are running off of) is set up/`no shutdown`.
 
This doesn't need to have a trunk port since it's only using the one VLAN.
### Configure the DHCP Server
Start out by referencing the subnet table--we need to ensure that the DHCP address pool is configured so that IPs remain in their proper range, and still allow for some static IPs in the beginning and/or end of the subnet. In general, it's a good idea to provide a few spare DHCP addresses in the pool above what's required whenever possible. Here's a screenshot of the DHCP configuration in Packet Tracer:
  
![image](https://user-images.githubusercontent.com/71037439/220749063-fa02b5d7-e669-4e4b-816e-5f703e4d2b34.png)
 
Keep in mind the techniques that were outlined in the earlier DHCP labs, especially when to use the "Add" versus "Save" option. Each of the VLANs has their own DHCP pool. 

IP Helper Addresses (Need to be on Data-Center-Core and Hospital Router, since they don't have multiple VLANs configured):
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
Use DHCP to autoconfigure most of the network setup!
### Configure DNS

The other server will be used for DNS. Like DHCP, turn on the service, and use the interface to add A records for each of the servers now in the network (ns.[BOX].com and dhcp.[BOX].com, respectively)
 
![image](https://user-images.githubusercontent.com/71037439/220521578-1581ec86-6868-4594-bf4f-ffb903798225.png) 

The DNS server address can now be added to the DHCP server settings:
 
![image](https://user-images.githubusercontent.com/71037439/220521393-3d0fc1f7-55a5-4379-a2b1-ff4f757eae34.png)


# Issues and Troubleshooting
The primary troubleshooting issue that I faced in this lab was forgetting to set VLAN 1 (default) to `no shutdown` in order to ensure it's turned on. Because it wasn't active, I wasn't able to get my DHCP working as expected. Once I did this, the issue cleared and DNS also started working.
# Questions/Reflection
I learned quite a few useful techniques for working with Packet Tracer in this lab, namely copy/pasting configurations between the CLI, changing the Packet Tracer settings to permanently show interface names, and configuring the file so it automatically backs itself up. Configuring local DNS was the easiest element of this lab, and I spent most of my time working with the VLAN databases.