# Routing

## Path Determination

<u>Preferred Route</u>  
\- the longest match (most bits in common) is always preferred  
\- try to get as specific as possible

**Default route**: static or dynamically configured next-hop address to use when the longest match is 0  
**Administrative Distance**: ranked "trustworthiness" of a route (low is better)

<u>Routing Sources</u>  
\- directly connected  
\- static routes  
\- dynamic routing protocols

<u>Route Table Principles</u>  
\- router decisions are independent from each other  
\- separate routing tables do not need to agree  
\- return routing is not guaranteed

<u>Load Balancing</u>  
\- when two or more paths to a single dest have equal cost metrics, the router uses both  
\- multiple exit interfaces, one for each path

### Dynamic Protocols
<u>Routing Info Protocol (RIP)</u>  
\- metric is "hop count"  
\- each router along the paths adds a count  
\- max of 15 hops

<u>Open Shortest Path First (OSPF)</u>  
\- metric is "cost"  
\- based on the cumulative bandwidth from source to dest  
\- faster links have a lower cost than slower links

<u>Enhanced Interior Gateway Routing Protocol (EIGRP)</u>  
\- metric based on bandwidth and delay values  
\- can include load and reliability into the metric  
\- cisco proprietary  
\- supports unequal load balancing

## Packet Forwarding Process
1. packet arrives on ingress port and is de-encapsulated
2. router examines dest ip and consults routing table
3. router find the longest matching prefix in the table 
4. router re-encapsulates and send packet on egress port
5. if there is no matching route (no default route), packet is dropped

<u>Directly Connected Next Hop</u>  
\- router encapsulates with destination ip and new mac address  
\- packet goes out (typically on an ethernet LAN)

<u>Remote Next Hop</u>  
\- packet must be forwarded to a next-hop router  
\- address is indicated in the route entry  
\- ARP occurs to determine dest mac address  
\- dest ip address will be in ARP table or neighbor cache, not on the packet

### Forwarding Mechanisms

<u>Process Switching</u>  
\- legacy  
\- packet is forwarded to control plane, where the CPU matches the address and forwards to egress  
\- process happens for every packet, even if the destination is the same for a stream of packets

<u>Fast Switching</u>  
\- successor to process switching  
\- fast-switching cache stores next-hop info  
\- packet is forwarded to the control plane, where CPU first searches for a match in the cache  
\- if no match, it is process-switched and forwarded  
\- info is stored in the cache for the next packet

<u>Cisco Express Forwarding</u>  
\- default mechanism  
\- builds a Forwarding Information Base (FIB) and an adjacency table  
\- table entries are change-triggered to update  
\- FIB and adjacency table contain all necessary information

## Routing Table
\- contains a list of known routes  
\- direct networks, static routes, and dynamic protocols

<u>Directly Connected Routes</u>  
\- added to table just by configuring IPs  
\- direct next hop (per interface to pc or next router)  
\- local route (per interface, /32 bc the packet is for the router)

<u>Routing Codes</u>  
**L**  $\rightarrow$ address assigned to a router interface  
**C** $\rightarrow$ directly connected  
**S** $\rightarrow$ static route  
**O** $\rightarrow$ OSPF  
<b>*</b>  $\rightarrow$ default route candidate

<u>Route Table Structure</u>  
\- indented entry is a child route (subnet of a classful address)  
\- direct network will always be child routes because the local address prefix is always /32  
\- all IPv6 entries are formatted the same

<u>Route Table Format</u>  
1. Route source code
2. Dest network (with prefix length)
3. Administrative distance
4. Metric (route length)
5. Next-hop
6. Route timestamp
7. Exit interface
## Static Routing
\- no difference between IPv4 and IPv6  
\- default administrative distance is 1

<u>Static Route Types</u>  
**Next-hop**: only next-hop IP is defined  
**Directly connected**: only router egress interface is defined  
**Fully specified**: next-hop IP and egress interface are defined

<u>Stubnetwork</u>  
\- only one way in and out of the network  
\- set up a default next hop  

<u>Define Static Routes</u>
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