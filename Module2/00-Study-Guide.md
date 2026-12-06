# Final Exam Study Guide

## Review Topics

<u>Admin Distances</u>  
Direct: 0  
Static: 1  
BGP: 20  
EIGRP: 90  
OSPF: 110  
ISIS: 115  
RIP: 120  
Unknown: 255

*FastEthernet has 200mgb/s each interface*

<u>Switch Boot Sequence</u>
1. POST program tests CPU, DRAM, and flash file system
2. boot loader
3. boot performs low-level CPU initialization to check for memory
4. boot loader initializes the flash file system
5. boot loader locates and loads default IOS

<u>Boot System Command</u>  
\- initializes intefaces and runs config.text  
\- `show boot` to file what the current IOS boot file is set to  
\- if no boot file is dictated, it will use the very first it see  
\- dictate with `boot system [memory path]`

<u>LED Indicators</u>  
SYST: shows whether the system is receiving power and functioning properly  
RPS: redundant power supply  
STAT: port status mode indicator  
DUPLX: full (on) or half (off)  
SPEED: port speed mode indicator  
PoE: power over ethernet indicator  
*MODE button is used to switch between the different modes*

<u>Forwarding Methods</u>  
\- store and forward (check CRC)  
\- cut through  
	\- fast forward (read dest, then forward)  
	\- fragment free (read 64 bits not a runt, then forward)
	
<u>Configure SSH</u>  
1. configure a domain name  
`Router(config)# ip domain-name [domain name]`
2.  generate RSA key pairs  
`Router(config)# crypto key generate rsa`
3. configure user authentication--create a username and password pair  
`Router(config)# username [user] password [pass]`
4. configure VTY lines to support SSH  
`Router(config-line)# transport input ssh`
5.  support SSH version 2  
`Router(config)# ip version ssh 2`

## VLANs

<u>Types of VLANs</u>  
Data $\rightarrow$ dedicated to user-generated traffic  
Native $\rightarrow$ used for trunk links only  
Management $\rightarrow$ SSH/Telnet VTY traffic and should not have end user traffic. Typically the SVI for the Layer 2 switch.  
Voice $\rightarrow$ high priority, assured bandwidth, avoid congestion.

<u>Trunk</u>  
\- extend VLAN across the entire network (multiple switches)  
\- point to point link  
\- allow more than 1 VLAN  
\- by default, supports all VLANs

<u>Dynamic Trunking Protocol (DTP)</u>  
**access**: static access mode and and seeks to convert neighboring interface to trunk  
**auto**:  will become trunk interface if the neighboring interface is also trunk  
**desirable**:  seeks to become trunk by negotiating with other auto or desirable interfaces  
**trunk**: static trunk mode and seeks to convert neighboring interface to trunk

### Inter-VLAN Routing
<u>Legacy Inter-VLAN Routing</u>  
\- each VLAN requires one physical interface  
\- router port becomes a part of the VLAN  
\- not scalable

<u>Layer 3 (multi-layer) Switch</u>  
\- has routing software  
\- uses an SVI per VLAN to route  
\- low latency  
\- most common
#### Router on a Stick
\- VLANs connect to a single switch, which connects to a router  
\- router and switch are trunked  
\- does not scale beyond 50 VLANs

<u>Sub-Interface Connection</u>  
\- configured with an ip address and vlan assignment  
\- configured for different subnets according to vlan  
\- traffic is forwarded to appropriate subinterface  
create a subinterface: `encapsulation dot1q [vlan] {native}`

## Security 

<u>Dynamic ARP Inspection (DAI)</u>  
\-  doesn't relay gratuitous ARP replies  
\- intercepts all ARP messages on untrusted ports  
\- verifies ARP messages against DHCP binding table  
\- drops and logs invalid replies  
\- error-disables interface if ARP packet allotment is exceeded

### VLAN Security

**MAC Table Flooding**: add false entries until table runs out of space and deletes legit entries so switch floods traffic  
**VLAN Hopping**: configure a host to act like a switch to take advantage of automatic trunking by DTP so all VLANs are visible to attacker  
**Double-Tagging**: outer tag is native vlan, inner tag is a different vlan $\rightarrow$ actor sends traffic into the network and the switch strips tag and forwards the packet to the native VLAN  
**DHCP Starving**: flood DHCP with bogus mac addresses to gobble the all the leasable ips  
**DHCP Spoofing**: pretend to be a DHCP server and man-in-middle  
**Spoofed Addresses**: send gratuitous ARP message with a spoofed mac address and controlled ip so that switch will associate the spoofed mac address with a controlled ip (must be done reccurringly)

<u>Mitigation</u>  
\- disable DTP, CDP, unused ports and VLANs  
\- disable auto-trunking and only use native for trunk links  
\- set the native vlan to something else: `switchport trunk native vlan [vlan]`

### Port Security
\- run `shutdown` on all unused ports  
\- make sure the switch can only learn the appropriate number of addresses  
\- run `switchport port-security` (only accept one mac address by default)  
\- port goes into *error disabled* state if it gets more than the allotted number of macs  
\- use `show port-security {interface [interface]}`

<u>Port Security Options</u>  
Aging: set TTL (absolute or inactivity)  
Mac-address: assign static mac-address  
Maximum: number of ports to learning  
Violation: what to do after a violation

<u>Violation Options</u>  
**Shutdown**: immediately goes to error-disabled state and generates a syslog (default)  
**Restrict**: drops extra source addresses and generates a syslog  
**Protect**: drops extra source addresses no syslog

### DHCP Security

<u>Use DHCP Snooping</u>  
\- use on untrusted ports  
	\- admin managed devices, and some trunk links and server ports are typically trusted  
\- filters DHCP messages and rate-limits traffic

<u>DHCP Snooping Binding Table</u>  
\- source mac address of untrusted device and assigned ip address  
\- mac address and ip address are bound together

## Routing

<u>Routing Codes</u>  
**L**  $\rightarrow$ address assigned to a router interface  
**C** $\rightarrow$ directly connected  
**S** $\rightarrow$ static route  
**O** $\rightarrow$ OSPF  
<b>*</b>  $\rightarrow$ default route candidate

**Default route**: static or dynamically configured next-hop address to use when the longest match is 0  
**Administrative Distance**: ranked "trustworthiness" of a route (low is better)  
**Stub Network**: only one way in and out of the network (set up a default route)

### Forwarding

<u>Packet Forwarding</u>
1. packet arrives on ingress port and is de-encapsulated
2. router examines dest ip and consults routing table
3. router find the longest matching prefix in the table 
4. router re-encapsulates and send packet on egress port
5. if there is no matching route (no default route), packet is dropped

<u>Forwarding Mechanisms</u>  
Process Switching $\rightarrow$  every packet is forwarded to CPU  
Express Switching $\rightarrow$  only uncached next-hops are forwarded to CPU  
Cisco Express Switching $\rightarrow$ forwarding information database contains all necessary information (table entries are change-trigger updated)

### Static Routing

```cisco
ip route ipaddr subnet {ipaddr | interface [ipaddr]} [distance]
ipv6 route ipv6prefix/length {ipv6addr | interface [ipv6addr]} [distance]
```

<u>Default Rotues</u>  
\- act as a catch-all  
\- use \0 so every IP can match  
\-  indicated by * on table

*use `show ip route static` to view static routing table*

<u>Floating Static</u>  
\- backup path  
\- configured with a higher admin distance than the primary route  
\- router will choose lowest admin distance available

<u>Host Routes</u>  
\- not a network address  
\- 32 bit (IPv4) or 128 bit (IPv6) mask  
\- automatically installed when router IP is configured (packets meant for router)  
\- manually or dynamically configured

<u>Summary Routes</u>  
\- one route represents multiple nets/subnets  
\- smaller routing tables  
\- great stability

### Dynamic Routing

<u>Convergence</u>  
\- the time it takes for all the routers to agree on the topology of the network  
\- complete and accurate information about the network  
\- network is not operable until convergence

<u>IGP: Interior Gateway Protocols</u>  
\- routing within nets  
\- RIP, EIGRP, OSPF, ISIS

<u>EGP: Exterior Gateway Protocols</u>  
\- BGP (THE internet protocol)  
\- genuinely the backbone of the internet  
\- used for routing between nets

#### Distance Vector Protocols
\- distance (time or hop)  
\- vector/direction (next interface)  
*Ex: RIP, IGRP, EIGRP*

<u>Composite Metrics</u>  
\- bandwidth, delay, and load  
\- formulas vary by protocol

<u>Route Advertisment</u>  
\- routing by rumor  
\- broadcasted  
*router is considered a "stop sign"*

<u>Classful Protocols</u>  
*RIPV1 and IGRP*  
\- do not send subnet mask info in routing updates  
\- no VLSMs  
\- bad for discontiguous networks

#### Link State Protocols
\- every router independently knows the location of other routers  
\- converge faster  
\- more adaptive  
*Ex: OSPF, ISIS*

<u>Link-State Advertisement</u>  
\- routers build their "maps" together  
\- maps are independent  
\- summary information is flooded, while local information is not  
\- supports scability

## OSPF

<u>Types of Packets</u>
1. Hello packet  
	\- discovers neighbors  
	\- builds adjacencies
2. Database description packet  
	\- checks for database syncronization
3. Link-state **request** packet (LSR)  
	\- requests specific link-state records
4. Link-state **update** packet (LSU)  
	\- responds to LSR  
	\- contain LSUs (though the two are often conceptually combined)
5. Link-state **acknowledgement** packet (LSA)  
	\- acknowledges LSU  
	\- up to 11 types

<u>Databases</u>  
**Adjacency Database**  
	\- neighbors (unique to router)  
	\- established via bi-directional communication  
	`show ip ospf neighbors`  
**Link-State Database**  
	\- info about other routers in net  
	\- identical among routers  
	`show ip ospf database`  
**Routing Table**  
	\- list of routes generated after Dijkstra algorithm  
	\- how and where to send packets (unique to router)  
	`show ip route`

<u>SPF Tree</u>  
\- calculated through algorithm  
\- breadth-first search  
\- self router is places at root of tree

<u>Backbone Area</u>  
\- all networks have one  
\- typically labeled area 0  
\- all other areas must touch  
\- only one

<u>Always have a DR and BDR</u>  
\- designated by priority, then by router ID  
\- use highest loopback address  
\- always have at least one physical interface configured  
\- DR for life (no upsets) unless reset is triggered

<u>Updating Adjancencies</u>  
Normal Flooding: $2(\frac{n(n-2)}{2}) = n^2 - 1$  
	\- no DR  
DR Flooding:  
	\- collects and distributes LSAs to prevent overwhelm
	
<u>Point-to-Point Links</u>  
**What??**

<u>Link-State Operation</u>  
\- establish adjacencies (exchange hello packets)  
\- exchange link-state advertisements  
\- build link-state database  
\- execute SPF algorithm  
\- choose best route (to add to forward data)

**Down to Full State**
```mermaid
stateDiagram-v2

d : Down State
note left of d
	Router sends hello packets
end note

i : Init State
note left of i
	Router IDs are added to neighbor lists and responds with its own Hello packet and router ID
end note

2 : Two-Way State
note left of 2
	Communication becomes bi-directional. If in a point-to-point link, no DR/BDR election occurs.
end note
s : ExStart State
note left of s
	The higher router ID becomes master and sets sequence numbers
end note
e : Exchange State
note left of e
	DBDs contains LSA headers and routers send LSR until Link-State databases are synced.
end note
l : Loading State
note left of l
	Routers exchange LSRs and LSUs as necessary
end note
f : Full State
note left of f
	Link-State databases are complete and accurate. LSUs are sent as needed and every 30 minutes.
end note

d --> i : router recieves Hello packet
i --> 2 : hello packet contains Router ID of the sender

state Synchronization {
	2 --> s : DR BDR election is completed or unnecessary
	s --> e : routers exchange empty DBD packets
	e --> l : router information is required
}
e --> f : no more router information is required
l --> f : SPF algorithm runs 
```

<u>DR/BDR Election</u>
1. priority  
2. router ID  
3. loopback  
4. serial interface

## DHCP

<u>DORA</u>  
**D**iscover $\rightarrow$  client broadcasts to identify DHCP servers (DHCPDISCOVER)  
**O**ffer $\rightarrow$ DHCP host offers client an available address (first-come, first-serve) (DHCPOFFER)  
**R**equest: $\rightarrow$from client to accept offer  (DCHPREQUEST)  
**A**ck $\rightarrow$ from host to confirm (DHCPACK) or deny (DHCPNAK) assignment

<u>Lease Renewal</u>  
\- client sends a new DHCPREQUEST  
\- server sends DHCPACK  
\- if no ack recieved, client sends request again

<u>IP Helper</u>  
`ip helder-address addr`  
\- has DHCP server addr  
\- broadcast protocols are converted to unicast

## EtherChannel

<u>Switching Loops</u>  
\- happens when two ports link to the same switch  
\- if using store and forward, can overrun CPU (unicast storm)

<u>Spanning Tree Protocol</u>  
\- prevents switching loops  
\- blocks secondary port to prevent loop  
\- both links act as a logical interface (link aggregation) 
### Link Aggregation

<u>Rules</u>  
\- maximum 8 links aggregated  
\- loss of one link does not change topology  
\- can be layer 2 or layer 3 (routing)  
\- cannot bundle dissimilar (different bandwidth, trunk/access) interfaces

<u>Advantages</u>  
\- can be used to implement redundancy (software fix for a hardware issue)  
\- represented by a single logical interface to ensure configuration consistency  
\- aggregated ports are load-balanced

<u>Link Aggregation Control Protocol and Port Aggregation Protocol</u>  
\- LACP is IEEE (802.3ad)  
\- PAgP is Cisco proprietary

<u>Requirements</u>  
\- same speed  
\- same duplex  
\- same VLAN config

|      | Force Channel | Purse Port Channel | Allow Channel if other Port Requests |
| ---- | ------------- | ------------------ | ------------------------------------ |
| PAgP | On            | Desirable          | Auto                                 |
| LACP | On            | Active             | Passive                              |

<u>Config Steps</u>  
\- specify interfaces to aggergative  
\- create channel interface with `channel-group id mode active`  
\- update settings with `interface port-channel id`

---

**OSPF (Open Shortest Path First)**  
OSPF cost calculation using default reference bandwidth  

OSPFv2 configuration and troubleshooting  
Identifying identical data structures among OSPF routers  

**Other**  
Best practices for preventing VLAN hopping  
Using 'ip helper-address' for DHCP relay  
Excluding DHCP addresses and configuration issues  
Security policy with sticky MAC addresses

**IEEE 802.1Q header size (in bits)**  
Switch port configuration issues  
Allowed VLANs and native VLAN issues on trunks  
Interface type for packet forwarding decisions  
Reading output of 'show interfaces' and interface resets