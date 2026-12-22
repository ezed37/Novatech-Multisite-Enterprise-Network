# NovaTech Solutions Ltd - Enterprise HQ & Branch Network Design

A simulated multi-site enterprise network connecting the **Dubai Headquarters (HQ)** and the **London Branch Office**, designed, implemented, and documented using **Cisco Packet Tracer**, **Draw.io**, and **Microsoft Excel**.

---

## Network Topology

![Logical Topology](03_Topology_Diagrams/logical_topology.png)

---

## Project Overview

- **Client Scenario:** NovaTech Solutions Ltd (multi-site HQ and Branch office baseline with centralized core services)
- **Sites:**
  - **Dubai HQ:** `10.10.0.0/16` (VLSM segments: `10.10.10.0/26`, `10.10.20.0/28`, `10.10.30.0/28`)
  - **London Branch:** `10.20.0.0/16` (VLSM segments: `10.20.10.0/26`, `10.20.20.0/28`)
  - **WAN Link:** `203.0.113.0/30` (Point-to-Point Serial link on `Serial0/0/0`)

---

## Technologies & Features Implemented

- **VLAN Segmentation & Trunking (802.1Q):** Isolated departmental and server traffic across HQ and Branch switches with allowed VLAN lists and native/management VLAN hygiene.
- **Inter-VLAN Routing (Router-on-a-Stick):** Configured sub-interfaces on routers (`HQ-R1` and `LON-R1`) as default gateways for each VLAN.
- **Centralized DHCP & Relay (`ip helper-address`):** Provisioned dynamic addressing from `HQ-DHCP-SRV` (`10.10.30.10`) in HQ VLAN 30, with DHCP relay forwarded from London sub-interfaces.
- **WAN Routing:** Bidirectional static routing between Dubai HQ and London Branch across the `203.0.113.0/30` WAN link.
- **Centralized Server Services:**
  - `HQ-DHCP-SRV` (`10.10.30.10`): Centralized DHCP Server
  - `HQ-DNS-SRV` (`10.10.30.11`): Internal DNS / Core Service Reference

---

## Repository Structure

- `01_Project_Scope/` - Business requirements (`Business_Requirements.md`) and project scope
- `02_Diagrams/` - Draw.io source file and exported logical topology PNG
- `03_Documentation/` - VLSM IP addressing plan, static IP assignments, and device inventory (Excel)
- `04_Packet_Tracer_Simulations/` - Cisco Packet Tracer lab file (`novatech-enterprise.pkt`)
- `05_Device_Configurations/` - Running-config backups (`.txt`) for `HQ-R1`, `HQ-SW1`, `LON-R1`, and `LON-SW1`
- `06_Testing_and_Verification/` - Screenshots, CLI outputs, verification report, and incident log (`troubleshooting.md`)

---

## Verification Summary

- Verified `802.1Q` trunking and VLAN assignments across HQ and Branch switches.
- Confirmed end-to-end connectivity from London Branch PCs to HQ servers via ICMP (`ping`).
- Validated cross-WAN DHCP relay from `HQ-DHCP-SRV` after removing NAT/PAT overload interference on `HQ-R1` and `LON-R1` (advanced security controls such as ACLs, VPNs, and firewalls remain out of scope for this baseline).
- Full screenshots and test results are available in [`06_Testing_and_Verification`](06_Testing_and_Verification/Testing_Verification_Report.md)
