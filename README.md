# NovaTech Solutions Ltd — Multi-Site Enterprise Network

Multi-site Cisco Packet Tracer portfolio lab connecting **HQ (Dubai)** and **Branch (London)** over a `203.0.113.0/30` serial WAN link with VLSM addressing, 802.1Q trunking, PortFast access ports, and centralized DHCP services in HQ VLAN 30 (`10.10.30.0/28`).

## Repository Structure

- `topology/novatech-enterprise.pkt` — Working Packet Tracer simulation
- `configs/` — Saved `show running-config` backups (`HQ-R1`, `HQ-SW1`, `LON-R1`, `LON-SW1`)
- `docs/troubleshooting.md` — Incident log and root-cause notes (including NAT/PAT relay findings)

## Scope Note

Advanced security controls (ACLs, VPNs, firewalls) are intentionally out of scope for this baseline build. NAT/PAT overload was removed during lab validation after cross-WAN DHCP relay testing; inter-site RFC1918 exemption is documented as a follow-up for production builds.
