# 06 — Enterprise Networking (GNS3)

## What I learned
How enterprise networks are segmented and made redundant, using Cisco devices in GNS3.

## VLANs
- **What:** split one physical switch into several logical networks.
- **Why:** separate departments (security + less broadcast traffic).
```
vlan 10
 name HR
interface g0/1
 switchport mode access
 switchport access vlan 10
interface g0/0
 switchport mode trunk          ! carries multiple VLANs between switches
```

## EtherChannel
- **What:** bundle several physical links into one logical link.
- **Why:** more bandwidth and redundancy. If one cable fails, traffic continues.
```
interface range g0/1 - 2
 channel-group 1 mode active    ! LACP
show etherchannel summary
```

## OSPF
- **What:** a dynamic routing protocol. Routers share routes automatically.
- **Why:** no manual routes; the network adapts when a link goes down.
```
router ospf 1
 network 10.0.0.0 0.0.0.255 area 0
show ip ospf neighbor
show ip route ospf
```

## HSRP
- **What:** two routers share one **virtual gateway IP**; if the active one fails, the standby takes over.
- **Why:** hosts never lose their default gateway.
```
interface g0/0
 standby 1 ip 10.0.0.1
 standby 1 priority 110
 standby 1 preempt
show standby brief
```

## Takeaways
- Good network design = **segmentation** (VLANs) + **redundancy** (EtherChannel, HSRP) + **automation** (OSPF).
- Segmentation is also a security control: it limits how far an attacker can move.
