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
