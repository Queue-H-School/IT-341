# VLANs

<u>Segmentation</u>  
\- each VLAN can have its own IP addresses  
\- provide segmentation of group on devices on the same switch  
\- isolated BUM traffic  
\- smaller broadcast domains (without router)

<u>Benefits</u>  
\- better security  
\- simpler and more precise management  
\- reduced costs (compared to subnet)

*VLAN 1 is default management and data*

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

<u>VLAN Tags</u>  
\- 802.1Q tag  
\- marks VLANs  
\- tagged at ingress to first switch (the port knows which VLAN)  
\- tag is removed at egress from last port (end device never sees the tag)  
2 bytes marks .1Q  
3 bits priority  
1 bit drop eligible  
12 bit VLAN ID (VID)

<u>Native VLAN</u>  
\- default VLAN for untagged traffic  
\- default is VLAN 1 again  
\- different trunks can have different native VLANS

## VLAN Commands
`show vlan summary`

<u>VLAN Creation</u>  
`Switch# configure terminal`  
create VLAN `Switch(config)# vlan [number]`  
add name description `Switch(config-vlan)# name [name]`

<u>Port Assignment</u>  
`Switch(config)# interface [id]`  
set port mode `Switch(config-if)# switchport mode access`  
assign vlan membership `Switch(config-if)# switchport access vlan [number]`

<u>Deletion</u>  
\- deleting a vlan without unassigning port will cause port to show as inactive  
\- vlan.dat contains all VLAN info

<u>Trunk Config</u>  
`Switch(config)# interface [id]`  
set mode `Switch(config-if)# switchport mode trunk`  
change native vlan `Switch(config-if)# switchport trunk native vlan [number]`  
specify vlans allowed on trunk `Switch(config-if)# switchport trunk allowed {add} vlan [number,number,number]`

## Dynamic Trunking Protocol (DTP)
\- DTP runs by default on Cisco switches  
\- default mode is dynamic auto  
`Switch(config-if)# no negoatiate` disables DTP

**access**: static access mode and and seeks to convert neighboring interface to trunk  
**auto**:  will become trunk interface if the neighboring interface is also trunk  
**desirable**:  seeks to become trunk by negotiating with other auto or desirable interfaces  
**trunk**: static trunk mode and seeks to convert neighboring interface to trunk

## Inter-VLAN Routing

<u>Legacy Inter-VLAN Routing</u>  
\- each VLAN requires one physical interface  
\- router port becomes a part of the VLAN  
\- not scalable

### Router-on-a-Stick
\- VLANs connect to a single switch, which connects to a router  
\- router and switch are trunked  
\- does not scale beyond 50 VLANs

<u>Trunk Connection</u>  
\- router and switch connection must be a trunk  
\- make sure configuration is correct from both sides

<u>Sub-Interface Connection</u>  
\- configured with an ip address and vlan assignment  
\- configured for different subnets according to vlan  
\- traffic is forwarded to appropriate subinterface  
create a subinterface: `encapsulation dot1q [vlan] {native}`

### Layer 3 (multi-layer) Switch
\- has routing software  
\- uses an SVI per VLAN to route  
\- low latency  
\- most common

<u>SVI  Config</u>  
\- every VLAN needs a corresponding SVI  
\- don't forget no shut  
\- configure ip routing  
\- create an svi: `interface vlan [vlan]`

## VLAN Security Protocols

<u>Security Devices</u>  
VPN enabled router $\rightarrow$ provides secure connection to users from a public network into the enterprise network  
Next-Gen Firewall (NGFW) $\rightarrow$ provides stateful packet inspect, intrusion protection, advanced malware protection (AMP), and URL filtering  
Network Access Control (NAC) $\rightarrow$ AAA services typically incorporated into a broader overseer appliance

<u>Endpoint Security</u>  
\- host-based security features  
\- NAC, AMP, ESA, and WSA
 
 <u>Email Security Appliance (ESA)</u>  
 \- monitors SMTP  
 \- real-time updated from Cisco Talos every three to five mins  
 \- block known threats, remediate against malware, discard malicious emails, encrypt content

<u>Web Security Appliance (WSA)</u>  
\- AMP, application visibility, policy controls, and reporting  
\- can limit or block certain applications  
\- url filtering, malware scanning, encryption

### Access Control

<u>Authentication</u>  
Local (small nets) $\rightarrow$ stores credentials locally and authenticates against local database  
Server-based (larger nets) $\rightarrow$ router accesses central AAA server, uses remote authentication or terminal access protocols

<u>Authorization</u>  
\- automatic (no extra steps from the user)  
\- based on account attributes

<u>Accounting</u>  
\- collects and reports usage data  
\- detailed log of user commands (name, date, time)

<u>802.1X</u>  
\- port-based access control and authentication protocol that restrict unauthorized connections  
client (supplicant) $\rightarrow$ end device running 802.1X-compliant software  
switch (authenticator) $\rightarrow$ acts as an intermediary between client and auth server. requests info from both and then relays response to clinet  
authentication server $\rightarrow$ validates client identity and notifies authenticator
