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
* Larger autonomous systems (ASes) proved to be ineffectively handled by RIP routing
* RIP is a distance-vector protocol (the algorithm used limits the choice of best route/adapt to changing conditions)
* An example of poor scalability: It's impossible to use RIP when there's more than 15 hops between devices, since the cost value of infinity was set to 16.
##  Development and Standardization of OSPF
* IETF (Internet Engineering Task Force) recognized the fallbacks of RIP and began developing SPF (shortest path first)
* "O" stands for "Open", meaning the protocol was developed using the open and public RFC process (not proprietary, no license needed for use)
* "SPF" refers to the algorithm used, which allows routers to dynamically choose the shortest/most efficient path between networks
* First version = 1989, in RFC 1131
* v2 = 1991
* Current standard shown in RFC 2328 (as of publication in 2005)
* OSPF to the technical world means OSPFv2, since v2 is the only version in use now 
## Overview of OSPF Operation

## OSPF Features and Drawbacks
