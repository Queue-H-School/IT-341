# Dynamic Routing
 
<u>Convergence</u>  
\- the time it takes for all the routers to agree on the topology of the network  
\- complete and accurate information about the network  
\- network is not operable until convergence

<u>Properties</u>  
\- speed of propagation of routing info  
\- calculation of optimal paths  
\- older protocols (RIP) are slower and newer (EIGRP, ISIS, and OSPF) are faster

<u>Uses for Static Routing</u>  
\- small nets  
\- default routes  
\- stub nets

<u>Uses for Dynamic Protocols</u>  
\- managing large networks  
\- providing redundant paths  
\- automatically implementing alternative paths

<u>Security Constraints</u>  
\- configure encryption and security properties  
\- attacker can intercept and spoof dynamic routing packets

<u>IGP: Interior Gateway Protocols</u>  
\- routing within nets  
\- RIP, EIGRP, OSPF, ISIS

<u>EGP: Exterior Gateway Protocols</u>  
\- BGP internet protocol  
\- genuinely the backbone of the internet  
\- used for routing between nets

## Distance Vector Protocols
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

## Link State Protocols
\- every router independently knows the location of other routers  
\- converge faster  
\- more adaptive  
*Ex: OSPF, ISIS*

<u>Link-State Advertisement</u>  
\- routers build their "maps" together  
\- maps are independent  
\- summary information is flooded, while local information is not  
\- supports scability
