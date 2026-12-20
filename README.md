# Networking Portfolio

Hands-on networking labs by **Adrian Smith**, built to practice enterprise network design, routing, redundancy, and security. I hold the CompTIA A+ and Cisco CCNA certifications and am pursuing network engineering roles, with a long-term goal of Cloud Network Engineer.

Each project has its own folder with a README, device configs, topology files, and test evidence.

## Projects

| Project | Tools | Summary |
|---|---|---|
| [Enterprise Campus Network](enterprise-campus-network/) | Cisco Packet Tracer | Collapsed-core campus network with HSRP load sharing, Rapid PVST+, LACP, OSPF, centralized DHCP, and inter-VLAN ACLs |

More projects will be added here as I build them.

---

## Enterprise Campus Network

A simulated mid-sized company headquarters: five VLANs, two multilayer core switches, three access switches, an edge router, and internal servers. The goal was a design that resembles a real small-to-medium enterprise rather than a basic classroom topology.

![Topology](enterprise-campus-network/screenshots/enterprise-campuse-network-screenshot.png)

### What it demonstrates

| Area | Implementation |
|---|---|
| Switching | 5 VLANs, 802.1Q trunking, Rapid PVST+, LACP EtherChannel between cores, redundant access uplinks |
| Gateway redundancy | HSRP with load sharing: CORE1 is active for VLANs 10, 30, 99 and CORE2 for VLANs 20, 40, with preemption |
| STP and HSRP alignment | Root bridges match each VLAN's HSRP active gateway |
| Routing | Inter-VLAN routing on the multilayer switches, OSPF area 0 between CORE1, CORE2, and EDGE1, passive interfaces on client VLANs |
| Services | Centralized DHCP on SERVER1 with relay (`ip helper-address`) on both cores, DNS |
| Security | Extended ACLs between departments, applied identically on both cores so policy survives a failover |
| Planned | SSH-only management, port security, unused port shutdown |

### Network at a glance

| VLAN | Name | Subnet | Active gateway |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | CORE1 |
| 20 | SALES | 192.168.20.0/24 | CORE2 |
| 30 | IT | 192.168.30.0/24 | CORE1 |
| 40 | SERVERS | 192.168.40.0/24 | CORE2 |
| 99 | MANAGEMENT | 192.168.99.0/24 | CORE1 |

EDGE1 connects to each core over routed /30 links (10.0.0.0/30 and 10.0.0.4/30).

### Security policy

| Source | Policy |
|---|---|
| IT | Full access, no ACL |
| Admin | Servers and external networks allowed. Blocked from IT, Sales, and Management |
| Sales | Servers and external networks allowed. Blocked from IT, Admin, and Management |

### Design decisions and lessons learned

- **Collapsed core:** a separate core layer adds cost without benefit for a single-site network.
- **OSPF method:** the Packet Tracer 3560 IOS does not support interface-level `ip ospf 1 area 0`, so the cores use `network` statements.
- **ACL placement:** ACLs sit inbound on each client SVI on both cores, because HSRP gateway ownership moves during a failover.
- **Trade-off:** the demo ACLs permit everything not explicitly denied. A production network would use an allow-list with logging and a stateful firewall.

Full reasoning is in [design decisions](enterprise-campus-network/docs/design-decisions.md). Test results are in [verification and testing](enterprise-campus-network/docs/verification-and-testing.md).

### Files

```
enterprise-campus-network/
├── configs/        Startup configs for each device
├── docs/           Design decisions, addressing plan, test results
├── screenshots/    Topology and command output evidence
└── topology/       Packet Tracer file
```

---

## About me

I am completing an Associate's degree in Information Technology with a networking focus at Ranken Technical College, with plans to continue into a Bachelor's in Management Information Systems. My experience includes an IT internship at Safety National and an Operations Technician role at TierPoint. My interests are cloud networking, zero-trust security, and automation.

Contact: [rsmith.adrian@gmail.com](mailto:rsmith.adrian@gmail.com)
