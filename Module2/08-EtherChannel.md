# EtherChannel

![[switching-loop.png]]

<u>Switching Loops</u>  
\- happens when two ports link to the same switch  
\- if using store and forward, can overrun CPU (unicast storm)

<u>Spanning Tree Protocol</u>  
\- prevents switching loops  
\- blocks secondary port to prevent loop  
\- both links act as a logical interface (link aggregation)  

## Link Aggregation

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

## Configuration
\- make sure everything matches  
\- use range command on interfaces

<u>Steps</u>  
\- specify interfaces to aggergative  
\- create channel interface with `channel-group id mode active`  
\- update settings with `interface port-channel id`

<u>Verify</u>
```cisco
show interfaces port-channel
show etherchannel summary
show etherchannel port-channel
```

