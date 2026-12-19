# Verification and Testing

Record results as each test is run. Save the matching screenshot in `../screenshots/` and link it here.

## Phase 5: OSPF

| Check | Command | Expected | Result | Screenshot |
|---|---|---|---|---|
| EDGE1 neighbors | `show ip ospf neighbor` (EDGE1) | 1.1.1.1 and 2.2.2.2 in FULL | TODO | |
| Core neighbors | `show ip ospf neighbor` (CORE1, CORE2) | 3.3.3.3 in FULL | TODO | |
| Campus routes on EDGE1 | `show ip route ospf` (EDGE1) | Five 192.168.x.0/24 routes, two equal-cost paths | TODO | |
| Passive SVIs | `show ip protocols` (cores) | SVIs listed as passive | TODO | |

## Phase 6: DHCP

| Test | Expected | Result |
|---|---|---|
| Admin PC gets DHCP lease | 192.168.10.x, gateway .1, DNS set | TODO |
| Sales PC gets DHCP lease | 192.168.20.x, gateway .1, DNS set | TODO |
| IT PC gets DHCP lease | 192.168.30.x, gateway .1, DNS set | TODO |
| Helper address present on both cores | `show ip interface vlan <id>` | TODO |

## Phase 6: ACLs

| Test | From | To | Expected | Result |
|---|---|---|---|---|
| Ping | IT PC | Admin PC | Success | TODO |
| Ping | IT PC | Sales PC | Success | TODO |
| Ping | IT PC | Servers | Success | TODO |
| Ping | Admin PC | IT PC | Fail | TODO |
| Ping | Admin PC | Sales PC | Fail | TODO |
| Ping | Sales PC | IT PC | Fail | TODO |
| Ping | Sales PC | Admin PC | Fail | TODO |
| Ping | Admin / Sales PC | SERVER1 | Success | TODO |
| DHCP renew | Any client | n/a | Success | TODO |

Evidence: `show access-lists` with hit counts on the deny lines (both cores), and `show standby brief` confirming HSRP roles.

## Failover tests

| Test | Action | Expected | Result |
|---|---|---|---|
| HSRP failover | Shut CORE1 VLAN 10 SVI | CORE2 becomes active, clients keep connectivity | TODO |
| ACL after failover | Admin PC pings IT PC during failover | Still fails (policy enforced on CORE2) | TODO |
| EtherChannel | Shut one member link | Traffic continues, bundle stays up | TODO |
| STP convergence | Shut an access uplink | Alternate uplink forwards quickly | TODO |
| OSPF | Shut one EDGE1 link | Routes remain via the other path | TODO |
