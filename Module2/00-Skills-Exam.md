# Skills Exam II

Hostname, Passwords, Banner
```cisco
enable
hostname
enable secret {pass}

line console 0
password {pass}
login

line vty 0 4
password {pass}
login

service password-encryption
banner motd $ Message $
exit
copy running-config startup config
```

## Configure IP Addresses
```cisco
interface {intf}
ip address {addr} {mask}
ipv6 address fe80::1 link-local
ipv6 address {addr/mask}
no shutdown

show ip interface brief
show ipv6 interface brief
copy running-config startup-config
```

Static Default Route
```cisco
ip route 0.0.0.0 0.0.0.0 {addr/intf}
ipv6 route ::/0 {addr/intf}
```

<u>Other Notes</u>  
\- Floating Route $\rightarrow$ add a distance (80 in the labs)  
\- Shutdown unused interfaces on switches and routers

## SSH Access

<u>Steps</u>
1. domain name and username
2. enable on VTY lines and configure login method (local)
3. erase existing key pairs and add new keys
4. auth parameters

```cisco
ip domain-name example.com
username admin secret pass

line vty 0 4
transport input ssh
login local

crypto key zeroize rsa
crypto key generate rsa

ip ssh time-out 90
ip ssh authentication-retries 2
ip ssh version 2

copy running-config startup-config
```

## Configure OSPF

<u>Enable on Router</u>
1. enable
2. add directly connected networks
```cisco
route ospf {id}
network {addr} {wildcard} area 0

show ip ospf neighbor
```

Update Router IDs
```cisco
show ip protocols

interface loopback {num}
ip address {addr} {mask}
end
copy running-config startup-config

reload
```

Passive-Interface
\- for interfaces not connected to other OSPF routers
```cisco
router ospf {id}
passive-interface gigabitEthernet {num}
end

show ip ospf interface gigabitEthernet {num}
exit
copy running-config startup-config
```