# Open Shortest Path First (OSPF)

## Overview
\- link-state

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

<u>Single Area</u>  
\- designated by a number (usually zero)  
\- flat topology  

<u>Multiple Areas </u>  
\- everything touches area zero  (connected by ABRs)  
\- all same-area routers have the same "map"  
	\- localizes the impact of a topology change  
	\- smaller routing tables  
	\- reduced overhead  
\- SPF tree will keep track of how often SPF updates  
	\- should only run once  
	\- quiet for thirty minutes (just to make sure nothing goes "stale")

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

### Link-State Operation
\- establish adjacencies (exchange hello packets)  
\- exchange link-state advertisements  
\- build link-state database  
\- execute SPF algorithm  
\- choose best route (to add to forward data)

<u>Link-State Updates</u>  
\- LSU forward OSPF routing updates  
\- LSA contain state and cost of each link  
\- LSAs are flooded to direct neighbors  
\- all routers in the area recieve all LSAs

<u>Build Topology</u>  
\- after LSAs, link-state database will hold accurate and complete topolgy  
\- SPF algorithm is executed  
\- best paths are added to routing table

### Down $\Large \rightarrow$ Full State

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

## Configuration
### Init OSPF
```cisco 
router ospf {process}
```

Loopback Router ID
```cisco
interface Loopback {num}
ip address {addr} {mask}
```

Manual Router ID
```cisco
router-id {num}
```

Reset Process
```cisco
clear ip ospf {process}
```

### Network Config

<u>Wildcard Mask</u>  
\- inverse of subnet mask  
\- subtract subnet mask from FF.FF.FF.FF  
ex: /24 $\rightarrow$ 255

Network
```cisco
network {addr} {wildcard-mask} area {id}
```

<u>Passive Interfaces</u>  
\- prevent transmission of routing messages  
\- all network to be advertised  
\- for interfaces that are not connected to other OSPF-enable routers

```cisco
router ospf {num}
passive-interface loopback {num}
```

<u>Propagate Default Static Route</u>
```cisco
interface {intf}
ip address {addr} {mask}
exit
ip route {default-addr} {wildcard} {intf}
router ospf {process}
default-information originate
```

<u>Set Priority</u>  
0 = DROTHER  
1 = likely DR  
255 = unlikely DR
```cisco
ip ospf priority {val}
```

<u>Cost Value</u>  
\- configure metric  
\- default setting is too small

Auto Configure (Router)
```cisco
auto-cost reference-bandwidth 10000
```

Manually Set (Interface)
```cisco
ip ospf cost 10
```

### Verification
Router Roles
```cisco
show ip ospf interface {interface}
```

Adjacencies
```cisco
show ip ospf neighbor
```