# Dynamic Address Assignment

## DHCP

<u>DORA</u>  
**D**iscover $\rightarrow$  client broadcasts to identify DHCP servers (DHCPDISCOVER)  
**O**ffer $\rightarrow$ DHCP host offers client an available address (first-come, first-serve) (DHCPOFFER)  
**R**equest: $\rightarrow$ from client to accept offer  (DCHPREQUEST)  
**A**ck $\rightarrow$ from host to confirm (DHCPACK) or deny (DHCPNAK) assignment

<u>Lease Renewal</u>  
\- client sends a new DHCPREQUEST  
\- server sends DHCPACK  
\- if no ack recieved, client sends request again

<u>IP Helper</u>  
`ip helder-address addr`  
\- has DHCP server addr  
\- broadcast protocols are converted to unicast

### Configure DHCPv4

Enable/Disable
```cisco
service dhcp
no service dhcp
```

Determine pool of addresses
```cisco
ip dhcp excluded-address low [high]
ip dhcp pool poolname
```

Network Setup
```cisco
default-router addr
dns-server addr
domain-name dname
lease {days [hours [minutes]] | infinite}
```

Verification
```cisco
show running config
show ip dhcp binding
show ip dhcp server statistics
```

Config Ethernet Interface
```cisco
ip address dhcp
no shutdown
```

## IPv6 Assignment
\- most windows hosts are automatically configured dynamically

<u>Link-Local Addresses (LLA)</u>  
\- router advertisement to help auto-config IPv6 assignment  
\- link-local address is automatically created on boot  
\- host does not create a GUA because the network did not have a router to provide instructions

<u>Zone IDs</u>  
\- denoted by % sign and number  
\- used by OS to associate LLA with specific interface

### ICMPv6
\- combinations of RA flag and messages inform host of available options  
\- host OS follow suggestion of RA, actual decision is made by the host

<u>Stateless -- SLAAC Only</u>  
\- RA provides all info (including gateway and GUA)

<u>Stateless -- SLAAC and DHCP</u>  
\- RA inform hosts to contact server for assignment  
\- hosts use RA for GUA assignment and get additional info from DHCP

<u>Stateful -- DHCP</u>  
\- DHCPv6 server manages assignment  
\- RA inform hosts to contact server for assignment  
\- host obtains default gateway info from RA

<u>RA Flags</u>  
**A**utoconfiguration $\rightarrow$ use stateless SLAAC to create IPv6 (Stateless --SLAAC only)  
**O**ther $\rightarrow$ additional info is available from stateless DHCP  (Stateless -- SLAAC and DHCP)  
**M**anaged $\rightarrow$ use a stateful DHCP server (Stateful)

### SLAAC
\- enables hosts to create their own GUA without DHCPv6 server  
\- because manual IPv6 assignment sucks

<u>Periodic Messaging</u>  
\- SLAAC sends periodic ICMPv6 RA messages (approx every 200 secs)  
\- provide addressing and other config info for hosts  
\- host can send Router Solicitation (RS) to request RA

<u>Enabling</u>  
LLA $\rightarrow$ fe80::1  
GUA $\rightarrow$ 2001:db8:acad:1::/1-64  
all nodes $\rightarrow$ FF02::1 (RA multicast)  
all routers $\rightarrow$ FF02::2 (RS multicast)

<u>GUA Generation</u>  
Random $\rightarrow$ 64 bit ID is randomly generated (Windows 10 hosts)  
EUI-64 $\rightarrow$ host creates an interface ID using mac address and inserts "fffe" into the middle of the address (potentially vulnerable)

<u>Duplicate Address Detection</u>  
\- not really required (unfathomable amount of IPv6 addresses), but IETF reccomends  
\- neighbor solicitation with solicited-node multicast address  
	$\rightarrow$ last 24 bits of IPv6 create the address  
\- if no neighbor advertisement, address is unique

## DHCPv6 Operation

<u>Device Roles</u>  
Server $\rightarrow$ provides DHCP services  
Client $\rightarrow$  acquires IPv6 info from server  
Relay Agent $\rightarrow$ router provides forwarding services when the client and server located on different networks

```mermaid
sequenceDiagram
create participant H as Host
create participant R as Router
H->>R: RA
R->>H: RS
create participant S as DHCPv6 Server
H->>S: SOLICIT
S->>H: ADVERTISE
H->>S: REQUEST
S->>H: REPLY
```

<u>SARR</u>  
**Solicit**  
**Advertise**  
**Request**  
**Reply**

[<img src="images/sarlacc.jpg" width="400"/>](image.png)