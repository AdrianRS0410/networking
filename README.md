# Enterprise Campus Network (Cisco Packet Tracer)

A simulated mid-sized company headquarters network built in Cisco Packet Tracer. The design uses a two-tier collapsed core with redundant Layer 3 gateways, dynamic routing, and department-level security policy.

**Target skills:** enterprise network design, configuration, troubleshooting, redundancy, routing, and security (CCNA 200-301 topics).

![Topology](topology/topology-diagram.png)

## Technologies Implemented

| Area | Implementation |
|---|---|
| Switching | 5 VLANs, 802.1Q trunking, Rapid PVST+, LACP EtherChannel |
| Gateway redundancy | HSRP with load sharing across CORE1 and CORE2 |
| Routing | Inter-VLAN routing on multilayer switches, OSPF area 0 |
| Services | Centralized DHCP on SERVER1 with relay (`ip helper-address`), DNS |
| Security | Extended ACLs between departments, applied identically on both cores |
| Planned | SSH-only management, port security, unused port shutdown |

## Equipment

| Device | Qty | Hostname | Role |
|---|---:|---|---|
| Cisco 2911 | 1 | EDGE1 | Edge/WAN router |
| Cisco 3560-24PS | 2 | CORE1, CORE2 | Collapsed core/distribution (Layer 3) |
| Cisco 2960 | 3 | ACC1, ACC2, ACC3 | Access layer |
| Server-PT | 2 | SERVER1, SERVER2 | Internal servers |
| PCs | 6-8 | Various | End-user devices |

## VLAN and Addressing Plan

| VLAN | Name | Subnet | HSRP VIP | CORE1 SVI | CORE2 SVI | Active Gateway |
|---|---|---|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | .1 | .2 | .3 | CORE1 |
| 20 | SALES | 192.168.20.0/24 | .1 | .2 | .3 | CORE2 |
| 30 | IT | 192.168.30.0/24 | .1 | .2 | .3 | CORE1 |
| 40 | SERVERS | 192.168.40.0/24 | .1 | .2 | .3 | CORE2 |
| 99 | MANAGEMENT | 192.168.99.0/24 | .1 | .2 | .3 | CORE1 |

### Routed Point-to-Point Links

| Link | Subnet | EDGE1 | Core |
|---|---|---|---|
| EDGE1 to CORE1 | 10.0.0.0/30 | 10.0.0.1 | 10.0.0.2 |
| EDGE1 to CORE2 | 10.0.0.4/30 | 10.0.0.5 | 10.0.0.6 |

OSPF router IDs: CORE1 `1.1.1.1`, CORE2 `2.2.2.2`, EDGE1 `3.3.3.3`.

## Project Phases

| Phase | Description | Status |
|---|---|---|
| 1 | Network design and addressing plan | Complete |
| 2 | VLANs and Layer 2 configuration | Complete |
| 3 | Inter-VLAN routing and HSRP | Complete |
| 4 | Spanning tree and EtherChannel | Complete |
| 5 | OSPF | TODO: mark verified after neighbor and route checks |
| 6 | DHCP and ACLs | TODO: mark complete after the verification matrix passes |
| 7 | SSH, port security, unused ports | Planned |

## Security Policy Summary

| Source | Policy |
|---|---|
| IT (30) | Full access, no ACL |
| Admin (10) | Servers and external allowed. Blocked from IT, Sales, Management |
| Sales (20) | Servers and external allowed. Blocked from IT, Admin, Management |

ACLs are applied identically on both multilayer switches so security policy is preserved during HSRP failover. See [docs/design-decisions.md](docs/design-decisions.md) for the reasoning and trade-offs.

## Verification Evidence

Test results and screenshots are in [docs/verification-and-testing.md](docs/verification-and-testing.md) and the `screenshots/` folder.

## Repository Layout

```
topology/      Packet Tracer file and diagram
configs/       Running configs per device (saved after each phase)
docs/          Design decisions and test results
screenshots/   Command output evidence
```

## Lessons Learned

- **Interface-level OSPF is not available on the Packet Tracer 3560 IOS.** The `ip ospf <pid> area <id>` command was unavailable on the switches, so OSPF uses `network` statements. (Confirm this matches what you observed, and edit if not.)
- **ACL troubleshooting:** TODO add the root cause you found when the Sales-to-IT ping succeeded.
