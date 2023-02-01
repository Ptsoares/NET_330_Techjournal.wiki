# 10.10.1: The DHCP Server and Routers
* Permits wired or mobile host to "dynamically" obtain its IP address from the network DHCP server when it joins a network--as opposed to the administrator.
* The host will maintain this IP while it's connected to the network AND in use
* Additional information such as subnet mask, gateway IP, and DNS server IP is available through DHCP
![image](https://user-images.githubusercontent.com/71037439/216102048-e3b18a5e-ab30-4258-a6ca-9cbb4f959bc5.png)
* DHCP shouldn't require a server on each subnet
* Each network has at least one DHCP server
* The administrator must configure the router such that it knows the IP of this DHCP server
* DHCP must work across routers or through BOOTP relay agents (BOOTP stands for bootstrap protocol, listens on port 68--relay agent can run on any machine that has knowledge of local routers, so it doesn't need to be an internet gateway)
# 10.10.2: DHCP Protocol
Correspondence between DHCP client and network's DHCP server:
![image](https://user-images.githubusercontent.com/71037439/216103402-26c8db79-c674-42b6-9cb3-ef19721eb110.png)

1. Client broadcasts DHCP DISCOVER using source port 68 to DHCP server's port 67
2. Router knows the IP address of the DHCP server and forwards the message to it
3. DHCP server responds with a DHCP OFFER broadcast to client port 68--the yiaddr (offered IP)
4. Client formally requests this IP address provided by the DHCP server with a DHCP REQUEST
5. DHCP server responds with a DHCP ACK--client is now allowed to use the address on the network
NOTE: Since there can be more than one DHCP server on a network, a client may receive more than one offer--the client then only requests one of them.

DHCP interaction:
1. DISCOVER (client)
2. OFFER (server)
3. REQUEST (client)
4. ACK (server) 
 
A relay agent is a small program that relays DHCP messages between clients and servers on different subnets.
* Relay agents within routers pass  messages to DHCP servers on different subnets
* When a DHCP server receives the DISCOVER message, it sends the OFFER to the relay agent identified in the gateway IP address (GIADDR) field of the DISCOVER message. The router then relays the address lease OFFER to the client using their MAC address.

DHCP OFFER and ACK contain Your IP Address (YIADDR) and the DHCP Option Field section with various options being sent by the server, i.e.,
1. The subnet mask
2. The default gateway
3. The lease time
4. the DNS server address or Windows Internet Name Service (WINS), ex. Network-Based Input/Output System (NetBIOS) 
# 10.10.3: The Reuse of a Previously Allocated Network Address
Most servers are configured to let a client reuse a previously allocated network address, thus reducing broadcast traffic from DHCP DISCOVER and DHCP OFFER messages.
* Client broadcasts a DHCP REQUEST on its subnet--message includes client's network address in the "requested IP address" option (CIADDR or clientIP is not filled). This message is passed onto the DHCP servers not on the same subnet. Servers with knowledge of the client's config respond with a DHCP ACK
* The client checks the parameters of the ACK and notes the lease time, which is implicitly identified by the Client Identifier or ClientHardwareAddress (CHADDR) and the network address.

Client Source Port == 68
Destination Port (DHCP Server) == 67
