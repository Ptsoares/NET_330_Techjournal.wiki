# Overview Page
The goal of this reading is to define and provide a high-level overview of OSPF so that students become more comfortable with the networking concept. 
## The issue
* Routing Information Protocol (RIP) has serious scaling and performance issues when it's applied in an automated and/or large scale situation. 
* OSPF offers a solution to this issue, which was created in the 80's
## What OSPF offers
* Uses the link-state or shortest path first routing algorithm
* Routes can be dynamically selected based on the network state
* Additional benefits include automatic load sharing and hierarchal topology
## Downsides
* Complexity is a barrier to use, and therefore is often only implemented when necessary
# OSPF Overview
* Larger **autonomous systems (AS)** proved to be ineffectively handled by RIP routing
* RIP is a distance-vector protocol (the algorithm used limits the choice of best route/adapt to changing conditions)
* An example of poor scalability: It's impossible to use RIP when there's more than 15 hops between devices, since the cost value of infinity was set to 16.
##  Development and Standardization of OSPF
* IETF (Internet Engineering Task Force) recognized the fallbacks of RIP and began developing SPF (shortest path first)
* "O" stands for "Open", meaning the protocol was developed using the open and public RFC process (not proprietary, no license needed for use)
* "SPF" refers to the algorithm used, which allows routers to dynamically choose the shortest/most efficient path between networks
* First version = **1989**, in RFC 1131
* v2 = 1991
* Current standard shown in RFC 2328 (as of publication in 2005)
* OSPF to the technical world means OSPFv2, since v2 is the only version in use now 
## Overview of OSPF Operation
* Fundamental concept: **link-state database (LSDB)**
* Each router has a copy of the LSDB that shows the current state of the AS
* Each link to a network/another router has an entry and an accompanying cost (metric)
* This cost/metric includes aspects of performance beyond simply hop count (what RIP uses in routing tables)
* AS information moves around via **link-state advertisements (LSAs)**
* Updates are sent when changes occur to keep routers up to date
* Routers use their LSDB to determine a shortest-path tree (lowest-cost route to any location)
* New information means the tree is recalculated
* **If more than one route has an equal cost, traffic can be shared among the routes** 
## OSPF Features and Drawbacks
* Supports authentication
* Supports three major types of IP addressing: classful, subnetted classful, and classless
* In very large ASes, routers can be grouped into a hierarchical topology (improved performance due to less LSA traffic)
* Harder to use/maintain than RIP, therefore it's used more often in larger/high performance ASes
# OSPF Basic Topology and the Link-State Database (LSDB)
* OSPF is made to conduct routing in large and small ASes
* When there are less routers, the whole AS is managed as a single entity (basic topology)
* When basic topology is used, all routers are peers--each router communicates with each other router, with each having a copy of the LSDB
* The LSDB takes nodes and their connections, and puts them into a table to view all connections simultaneously
* The LSDB shows which routers have direct connections and the next routers direct connections, etc.
* The "cost" value can be set up based on any given networking criteria
## OSPF Basic Topology
Here's an example of a LSDB for a simple AS: 

![image](https://user-images.githubusercontent.com/71037439/222936691-0df14f5d-19c6-4a93-a253-81124a080ae2.png)
 
And here's an accompanying network map for reference:

![image](https://user-images.githubusercontent.com/71037439/222936719-5a8c5b09-086a-4c55-accd-9886db394851.png)

* Each of the bullets in the table above would be replaced with a value indicating the cost
* The LSDBs must be symmetric (i.e. the dot locations must match), but the costs don't need to (i.e. the values can be different from table to table)
* There's no cost to reach a router from a network, in order to avoid multiple competing costs (ex. **reaching a network from a router cost** is the proper cost value--each router is a member of the network it's connected to)
## LSDB Information Storage and Protection
* Each router has a copy of the LSDB, but the database itself isn't made from an individual router (distant, indirect connections are included in an LSDB)
* LSAs are used to get a newly connected router "up-to-date" via OSPF messaging (covered later)
* OSPF is an interior routing protocol (only used inside the AS), so the boundary routers use OSPF for the interior connections, and another (exterior routing protocol) for communications with exterior routers
# OSPF Hierarchical Topology
* In order to account for the larger number of routers in a large AS, the communications (LSAs) would increase--to accommodate for this issue, hierarchical topology is implemented, so that not all routers are peers and performance doesn't suffer--and not every router has to have an exhaustive LSDB
## OSPF Areas
* AS in this context is no longer a single, flat structure--it's now hierarchical
* The AS is split into areas that have a certain amount of contiguous routers and networks
* These specific areas are managed by the routers within (like a virtual AS within the actual, much larger AS)
* These areas are interconnected, allowing information to be shared among all the areas of the AS
* An area ~= sub-AS
* Routers that are within >1 area have LSDBs for each area, and link the areas together (share routing information)
## Router Roles in OSPF Hierarchical Topology
* This topology is hierarchical because all the routers in the AS are no longer peers in a single group
* The higher level of a two-layer hierarchy is called the **backbone** (area 0)
* Routers have different roles depending on connection type and location (this doesn't connect to the boundary router designation): 

**Internal Routers** are only connected to routers or networks within a single area (LSDB for just that area)

**Area Border Routers** are connected to routers or networks in multiple areas (LSDBs for each area they are in)

**Backbone Routers** include all Area Border Routers, but also includes any routers that connect to any other backbone routers (which are considered area 0 routers if that's all they do)

* Thus, only backbone routers need to know the details of the entire AS and it's areas
* Routing in this model occurs in 1 of 2 ways, depending on device location:
1. If source + destination = same area, routing occurs over networks/routing in that area
2. If source + destination != same area, the datagram is routed from the source to an area border router in the source area, over the backbone to the destination area border router, and finally delivered to its destination

* Here's an example of the same AS from earlier, but using a hierarchical model:

![image](https://user-images.githubusercontent.com/71037439/222937892-7781f450-3808-4854-a403-601df51bb18c.png)
 
In the example, routers RA and RD are internal routers, and routers RB and RC are area border routers (and thus also backbone routers). RA, RB, and RC will have LSDB data on Area 1, while RB, RC, and RD will have LSDB data on Area 2. RB and RC have a separate (shared) LSDB for the backbone that's essentially a combination of the two area's LSDBs
# OSPF Route Determination Using SPF Trees
* Each router in the AS or area has the same LSDB, thus it represents a neutral view of the connections between routers and networks
## The SPF Tree
* Each router assists in keeping the LSDB updated--but it needs to determine what routes it should use for datagrams it receives from other networks. Therefore, it needs a view of the internetwork from its own perspective, and not just a neutral view, like that of the LSDB.
* The router transforms the LSDB table into an SPF tree--the topology of information of the AS or area with the router that constructs the tree at the top. Each directly connected router/network is a layer down, and so on and so forth, etc.
* This tree (logical construct) can be used to calculate the cost for that router to reach any router or network in the AS or area. This results in the creation of a routing table that specifies the cost and the next hop since routers only need the next hop and not the whole path stored.
* This tree is dynamic and reliant on the LSDB--therefore, changes to the LSDB change the SPF tree and ultimately the routing table information
## OSPF Route Determination
Here's an example of the LSDB from earlier, where the dots have been replaced with costs:
 
![image](https://user-images.githubusercontent.com/71037439/222940363-9aacdedb-8dd1-4628-b339-bd73c2b237a9.png)

...and here's the associated logical visual aid for reference purposes:

![image](https://user-images.githubusercontent.com/71037439/222940408-10fa2000-1f39-418c-895d-f60f812ac58a.png)
 
Here's a visual of how the SPF Tree is "constructed" from the perspective of Router RC:

![image](https://user-images.githubusercontent.com/71037439/222940473-bde000ad-24c4-49a2-949d-2762f73a2ac0.png)
 
This diagram shows the establishment of the best path to various networks. Here's a quote from the reading about this process:

"The arrows here represent not the transfer of data, but rather the examination of various links from a router to other routers or networks. In panel 1, Router RC examines its LSDB and determines the cost for each of its directly linked devices. In panel 2, the second level of the SPF tree is constructed by adding to those numbers the costs of all routers/networks that connect to the routers/networks found in panel 1. (The black arrows represent looking back in the direction we came from in the prior step, which we don't pursue.) In panel 3 the process continues, resulting in the determination of a cost of 5 for Router RC to reach Network N1 and 10 to reach Network N4." 
 
### First Level
To construct the first level, establish directly connected devices.
### Second Level
To construct the second level, all devices that can be directly reached by the first level devices are identified--add the cost to reach each device on the first level to the cost of each device at the second level. Certain possibilities are eliminated since they're inefficient or irrelevant (ex. a path coming back to the source router)
### Third Level
Continue the process by looking for devices that connect to the filtered devices located on the second level, and filter out the viable options for this level as well. Continue as far out as the AS or area goes. 
 
Here is the table of calculated OSPF Routes after following the process above for the example:

![image](https://user-images.githubusercontent.com/71037439/222940704-72a7b2be-b826-4721-9694-400268f93276.png)

And here's the calculated SPF Tree (final results of calculation process):

![image](https://user-images.githubusercontent.com/71037439/222940735-e3ce91ed-ecea-4e7c-b6e3-12cb5fb0f8bc.png)

Note that the table and diagram above don't represent that if this were connected to a larger network, and RC was the backbone router, it would also contain routes for the other connected networks/areas.
# OSPF General Operation
* "The main job of OSPF is to facilitate the exchange of routing information between routers"
* Routers have the responsibility of timing and maintenance, as well as generating and responding to OSPF messages.
## OSPF Message Types
* **OSPF _doesn't_ use UDP**, it forms datagrams directly using protocol 89 for the Internet Protocol (IP) Protocol Field.
* There are five different message types:
1. Hello
2. Database Description
3. Link State Request
4. Link State Update
5. Link State Acknowledgement
* Hello is a form of DISCOVERY for adjacent routers 
* Database Description contains the topology of the AS or area (contains the LSDB)--large messages may be sent in sequences
* Link State Requests are used by a router to request updated information about parts of the LSDB from another router (specifies the links the sender wants more information on)
* Link State Updates contain the updated information about links on the LSDB -- they're responses to the Link State Requests (often broadcast by routers regularly)
* Link State Acknowledgements are an explicit acknowledgment of receipt.
## OSPF Messaging
* When a router starts, a Hello message is sent to determine if nearby routers are running OSPF, and it uses hello messages 
## OSPF Message Authentication
There are three types of message authentication, ranging from least to most secure:
1. Null authentication (none)
2. Simple Password Authentication
3. Cryptographic Authentication
# OSPF Message Formats
Here's a more detailed breakdown of the five different message formats:
## OSPF Common Header Format
* All message types share a similar message structure, beginning with a shared 24-byte header
* Below is a table detailing the header contents:

![image](https://user-images.githubusercontent.com/71037439/222942490-7ee850fa-8fcb-4edc-a7b5-3182e5ce2979.png)

Here's the common datagram diagram:

![image](https://user-images.githubusercontent.com/71037439/222942515-39c71d85-a337-4f11-a0c6-dee97c3db9b1.png)

The body of the message depends on the message type. See RFC 2328 for the most detail.
## OSPF Hello Message Format
* Hello messages have a Type value of 1 in the header

![image](https://user-images.githubusercontent.com/71037439/222942567-8b7e987f-cfa0-40a3-be8c-9fc21c290dc0.png)

## OSPF Database Description Message Format
* Database Description messages have a Type value of 2 in the header

![image](https://user-images.githubusercontent.com/71037439/222942612-4949c67a-cec5-486e-8bf2-6e46fa0f5d9f.png)

## OSPF Link State Request Message Format
* Link State Request messages have a Type value of 3 in the header

![image](https://user-images.githubusercontent.com/71037439/222942644-879c0af7-159c-4930-a06e-86a720bfc368.png)

## OSPF Link State Update Message Format
* Link State Update messages have a Type value of 4 in the header

![image](https://user-images.githubusercontent.com/71037439/222942675-f5793896-7960-4d9c-82a0-83ead72cd655.png)

## OSPF Link State Acknowledgement Format
* Link State Acknowledgement messages have a Type value of 5 in the header

![image](https://user-images.githubusercontent.com/71037439/222942708-5a45ff39-558f-4794-a45e-883f017dff24.png)

## OSPF Link State Advertisements and the LSA Header Format
* Several message types (shown above) include LSAs, fields carrying topological information about the LSDB
* Each LSA has a common header with 20 bytes and then a number of fields to explain the link
* Here's a table to describe the header and the LS Types:

![image](https://user-images.githubusercontent.com/71037439/222942764-8ebec981-e3e0-4e72-89f7-6187715fdbe1.png)

* The body of the LSA has specific fields that are dependent on the value of the LS Type field:
1. For normal links to a router, the LSA includes ID of the router and metric to reach it + details about the router (i.e. boundary or border router)
2. LSAs for networks include subnet mask + info about other routers on the network
3. Summary LSAs include metric + summarized address + subnet mask
4. External LSAs include a number of additional fields allowing the router to communicate (see Appendix A of RFC 2328 for details)