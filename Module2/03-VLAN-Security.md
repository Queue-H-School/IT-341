# VLAN Security

## Attacks

<u>MAC Table Flooding</u>  
\- add false entries until table runs out of space and deletes legit entries  
\- when legit traffic comes through, switch floods it (sending it to attacker listening port)  
\- macof

<u>VLAN Hopping</u>  
\- configure a host to act like a switch to take advantage of automatic trunking by DTP  
\- all vlans on the switch are shared with the attacker, who can send and receive on any of them

<u>Double-Tagging</u>  
\- outer tag is native vlan, inner tag is a different vlan  
\- actor sends traffic into the network and the switch forwards the packet to the native vlan  
\- this process strips the outer tag so that the next switch just sees the second vlan and responds accordingly

<u>DHCP Attacks</u>  
\- starvation: flood DHCP with bogus mac addresses to gobble the all the leasable ips  
Spoofing: pretend to be a DHCP server and man-in-middle

<u>CDP Recon</u>  
\- turn off CDP as much as possible  
global configuration: `no cdp run`  
port configuration: `no cdp enable`

<u>Spoofed Addresses</u>  
\- send gratuitous ARP message with a spoofed mac address and controlled ip  
\- send illegitimate traffic so that switch will associate the spoofed mac address with a controlled ip (must be done reccurringly)

## Mitigation

<u>DTP</u>  
\- disable dtp: `switchport non-negotiate`  
\- disable unused ports and unused vlans  
\- set the native vlan to something else: `switchport trunk native vlan [vlan]`

<u>Trunking</u>  
\- disable trunking on all access ports  
\- disable auto trunking on trunk links  
\- native VLAN should only be used for trunk links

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

<u>Learning Options</u>  
\- static assignment (manual)  
\- dynamically learned (from the source address of a frame)  
\- dynamically learned -- sticky (commits mac addresses to running-config)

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

<u>Implement Snooping</u>  
enable snooping: `ip dhcp snooping`  
configure trusted ports: `ip dhcp snooping trust`  
configure untrusted: `ip dhcp snooping limit rate [rate]`  
\- enable in vlans: `ip dhcp snooping [vlans]`

### Dynamic ARP Inspection (DAI)
\-  doesn't relay gratuitous ARP replies  
\- intercepts all ARP messages on untrusted ports  
\- verifies ARP messages against DHCP binding table  
\- drops and logs invalid replies  
\- error-disables interface if ARP packet allotment is exceeded

<u>Implementation Guidelines</u>  
\- enable DHCP snooping globally  
\- enable snooping and DAI on selected vlan  
\- configure trusted interfaces for snooping and ARP inspection  
drop invalid packets: `S1(config)# ip arp inspection validate {[src-mac] [dst-mac] [ip]}`