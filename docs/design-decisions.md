# Design Decisions

## Collapsed core (two-tier)
CORE1 and CORE2 serve as both core and distribution. For a single-building, mid-sized site, a separate core layer adds cost and complexity without benefit. A three-tier design would be justified by multiple buildings or larger scale.

## HSRP on both multilayer switches with load sharing
Each core is active for a different set of VLANs (CORE1: 10, 30, 99. CORE2: 20, 40). Both switches carry traffic in normal operation, and either takes over the other's VLANs on failure. Preemption is enabled so the intended active gateway reclaims its role after recovery. Hosts use the HSRP virtual IP (.1) as their default gateway.

## STP root placement aligned with HSRP
Rapid PVST+ root bridges match the HSRP active gateway per VLAN. This keeps the Layer 2 forwarding path and the Layer 3 gateway on the same switch, avoiding an extra hop across the inter-core link.

## LACP EtherChannel between cores
Bundles links for bandwidth and redundancy, and is a vendor-neutral standard (unlike PAgP).

## OSPF with `network` statements
- Area 0, process 1, manual router IDs.
- `passive-interface default` on the cores with `no passive-interface` only on the EDGE1-facing link, so client VLANs are advertised but form no adjacencies.
- The Packet Tracer 3560 IOS does not support interface-level `ip ospf 1 area 0`, so traditional `network` statements are used.

## Centralized DHCP with relay
SERVER1 provides DHCP for VLANs 10, 20, 30. Each client SVI on both cores uses `ip helper-address` to forward requests to the server. Gateway handed to clients is the HSRP virtual IP, so leases remain valid during failover.

## ACL design
- Named extended ACLs applied inbound on each client SVI, closest to the source.
- Applied identically on both cores because gateway ownership changes on failover.
- Simplified deny-specific, permit-everything-else model for the demo.
- Echo-reply permit placed above the deny lines so IT-initiated pings can be answered.

**Trade-off:** a permit-by-default model is simpler but less secure than an allow-list. Production would permit only required services and end with an explicit deny, with `log` on deny lines. ACLs are stateless, and `established` only checks TCP flags, so a production network would use a stateful firewall for this.

**Production notes**
- Exclude gateway, SVI, and static addresses from DHCP pools explicitly (Packet Tracer servers use a pool start address instead).
- /31 point-to-point links (RFC 3021) are common in production.
- OSPF network type point-to-point on routed links avoids unnecessary DR/BDR election.
