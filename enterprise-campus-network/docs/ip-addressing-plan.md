# IP Addressing and VLAN Plan

## VLANs

| VLAN | Name | Subnet | Purpose |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | Administration |
| 20 | SALES | 192.168.20.0/24 | Sales |
| 30 | IT | 192.168.30.0/24 | IT |
| 40 | SERVERS | 192.168.40.0/24 | Internal servers |
| 99 | MANAGEMENT | 192.168.99.0/24 | Device management |

## Gateways (HSRP)

| VLAN | CORE1 SVI | CORE2 SVI | Virtual IP | Active | Standby |
|---|---|---|---|---|---|
| 10 | 192.168.10.2 | 192.168.10.3 | 192.168.10.1 | CORE1 | CORE2 |
| 20 | 192.168.20.2 | 192.168.20.3 | 192.168.20.1 | CORE2 | CORE1 |
| 30 | 192.168.30.2 | 192.168.30.3 | 192.168.30.1 | CORE1 | CORE2 |
| 40 | 192.168.40.2 | 192.168.40.3 | 192.168.40.1 | CORE2 | CORE1 |
| 99 | 192.168.99.2 | 192.168.99.3 | 192.168.99.1 | CORE1 | CORE2 |

## Routed links

| Link | Subnet | EDGE1 | Core |
|---|---|---|---|
| EDGE1 to CORE1 | 10.0.0.0/30 | 10.0.0.1 (Gi0/1) | 10.0.0.2 |
| EDGE1 to CORE2 | 10.0.0.4/30 | 10.0.0.5 (Gi0/2) | 10.0.0.6 |

TODO: confirm the core-side interface names from `show ip interface brief`.

## Static hosts

| Host | Address | Services |
|---|---|---|
| SERVER1 | TODO (planned 192.168.40.10) | DHCP, DNS, HTTP |
| SERVER2 | TODO | TODO |

## DHCP scopes (SERVER1)

| VLAN | Pool start | Gateway | DNS |
|---|---|---|---|
| 10 | TODO | 192.168.10.1 | SERVER1 |
| 20 | TODO | 192.168.20.1 | SERVER1 |
| 30 | TODO | 192.168.30.1 | SERVER1 |

VLANs 40 and 99 use static addressing.
