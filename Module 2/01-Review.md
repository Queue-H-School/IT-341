# Review
## Device Config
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

<u>Recovering From a System Crash</u>  
\- must be physically connected via console port
1. connect to console
2. unplug the switch power cord
3. reconnect power cord and press and the MODE button
4. hold MODe until SYS turns solid green
5. prompt becomes `switch:`

<u>Using SVI</u>  
\- SVI 1 is default  
\- good security practice is to use a random number for SVI  
\- for "up/up" state SVI must have corresponding VLAN  
\- use `sdm perfer dual-ipv4-and-ipv6 default` and reload to configure IPv6

<u>SVI Configuration </u>  
\- set up vlan interface  
\- set up ip addresses  
`Switch(config-if)# ip address [address]`  
`Switch(config-if)# ipv6 address [address]`  
\- don't forget `no shutdown`  
\- default gateway time  
`Switch(config)# ip default-gateway [address]`

<u>Switch Port Configuration</u>  
\- happens in ethernet interface  
\- adjust duplex and speed (usually unnecessary)  
`Switch(config-if)# duplex full` (or half)  
`Switch(config-if)# speed 100` in Mbps

<u>Auto MDIX</u>  
\- autodetect whether the cable is straight-through or crossover and can flip the pins programmatically  
\- review: crossover for like devices, straight through for different

<u>Show Interfaces Output</u>  
input error: total number of runts, giant, no buffer, CRC, frame, overrun, and ignored  
runts: number of runts (less than 64)  
giants: number of giants (more than 1518)  
CRC: checksum errors (probably a physical problem)  
output: prevented outgoing datagrams  
collisions: number of messages retransmitted due to Ethernet collision (never on full-duplex)  
late collision: collision that occurs after 512 bits of frame have been transmitted (excessive cable length most common)

<u>Loopback *Interface*</u>  
\- not a loopback address (127.0.0.1)  
\- used to simulate a link to the internet

<u>Show IP Route Codes</u>  
C: directly connected network  
L: local network  
S: static network  
O: OSPF

### Secure Remote Access
Telnet is in cleartext  
SSH is encrypted

IOS filename with K9 will support cryptographic communication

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

<u>Verify SSH</u>  
\- use PuTTY via PC to ssh to server  
\- on the host device, use `Switch# show ip ssh` to see ssh data
## Packet Switching

Ingress: into the port  
Egress: out of the port

<u>Forwarding Methods</u>  
\- store and forward (check CRC)  
\- cut through  
	\- fast forward (read dest, then forward)  
	\- fragment free (read 64 bits not a runt, then forward)

<u>Collision Domains</u>  
\- full duplex: no collisions  
\- most devices use auto-negotiation  
\- exist within a single connection  
\- broadcast domains have multiple collision domains

<u>Broadcast Domains</u>  
\- no router (a router will stop a broadcast domain)  
\- subnet groups (mostly)

