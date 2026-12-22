# Business Requirements Document (BRD) — NovaTech Solutions Ltd

## 1. Executive Summary

NovaTech Solutions Ltd is expanding operations across two international offices: a primary **Headquarters (HQ) in Dubai, UAE** and a **Branch Office in London, UK**. This document defines the business drivers, operational requirements, technical constraints, and success criteria for the baseline multi-site enterprise network infrastructure.

## 2. Business Objectives

- **Centralized Core Services:** Host shared infrastructure services (DHCP, DNS, and File Services) at the Dubai HQ to minimize hardware duplication and simplify administration.
- **Reliable Site-to-Site Connectivity:** Connect Dubai HQ and London Branch over a dedicated point-to-point WAN link (`203.0.113.0/30`) for seamless inter-office communication.
- **Departmental Traffic Segmentation:** Isolate general staff, IT/management administration, and server workloads into dedicated VLANs and VLSM subnets across both sites.
- **Scalable & Maintainable Addressing:** Implement Variable Length Subnet Masking (VLSM) to prevent IP wastage while supporting predictable future headcount growth.
- **Operational Documentation:** Maintain reproducible CLI configurations, topology diagrams, and incident logs to support rapid onboarding and troubleshooting.

## 3. Site & Departmental Requirements

| Site       | Location   | Role                        | Department / Function           | VLAN ID  | Subnet (VLSM)    | Target Host Capacity |
| :--------- | :--------- | :-------------------------- | :------------------------------ | :------- | :--------------- | :------------------- |
| **HQ**     | Dubai, UAE | Primary Hub & Core Services | General Staff (`HQ_USERS`)      | VLAN 10  | `10.10.10.0/26`  | Up to 62 hosts       |
| **HQ**     | Dubai, UAE | Primary Hub & Core Services | IT & Management (`HQ_MGMT_IT`)  | VLAN 20  | `10.10.20.0/28`  | Up to 14 hosts       |
| **HQ**     | Dubai, UAE | Primary Hub & Core Services | Core Servers (`HQ_SERVERS`)     | VLAN 30  | `10.10.30.0/28`  | Up to 14 hosts       |
| **Branch** | London, UK | Regional Office             | General Staff (`LON_USERS`)     | VLAN 110 | `10.20.10.0/26`  | Up to 62 hosts       |
| **Branch** | London, UK | Regional Office             | IT & Management (`LON_MGMT_IT`) | VLAN 120 | `10.20.20.0/28`  | Up to 14 hosts       |
| **WAN**    | Inter-Site | Point-to-Point Transit      | Dubai HQ ↔ London Branch        | N/A      | `203.0.113.0/30` | 2 router interfaces  |

## 4. Functional Requirements

1. **Automated IP Assignment:** End-user workstations and IT management hosts at both HQ and London must obtain IPv4 addresses, subnet masks, default gateways, and DNS server details dynamically from `HQ-DHCP-SRV` (`10.10.30.10`).
2. **Cross-WAN DHCP Relay:** `LON-R1` must forward local broadcast DHCP requests from London VLANs (`110` and `120`) to `HQ-DHCP-SRV` using `ip helper-address`.
3. **Inter-VLAN & Inter-Site Routing:** All authorized subnets across Dubai HQ and London Branch must achieve full Layer 3 reachability via Router-on-a-Stick sub-interfaces and static routing.
4. **Switching Optimization & Hygiene:** Access ports connected to end devices must enable Spanning Tree PortFast for fast link convergence, while unused switch ports remain administratively shut down.

## 5. Non-Functional Requirements

- **Availability:** Core routing and switching links must maintain deterministic convergence during normal link state changes.
- **Manageability:** All network devices (`HQ-R1`, `HQ-SW1`, `LON-R1`, `LON-SW1`) must follow standardized hostnames, interface descriptions, and backed-up running configurations in version control.
- **Reproducibility:** The entire architecture must be verifiable inside Cisco Packet Tracer using standard Cisco IOS CLI commands.

## 6. Scope Boundaries & Assumptions

- **In Scope:** VLSM IP planning, VLAN segmentation, 802.1Q trunking, Router-on-a-Stick inter-VLAN routing, bidirectional static routing, centralized DHCP/DNS/File server provisioning, DHCP relay (`ip helper-address`), configuration backups, and verification testing.
- **Out of Scope (Phase 1 Baseline):** Advanced perimeter security policies (ACLs, site-to-site IPsec VPNs, stateful firewalls), dynamic routing protocols (OSPF/BGP), and dual-ISP WAN redundancy.
- **Design Note:** NAT/PAT overload was excluded from the final validated baseline so cross-WAN DHCP relay traffic between `10.20.0.0/16` and `10.10.30.10` operates without translation interference.

## 7. Acceptance Criteria

- [x] All HQ and London VLANs are provisioned with valid VLSM gateways and 802.1Q trunks.
- [x] `HQ-PC1`, `HQ-PC2`, `LON-PC1`, and `LON-PC2` dynamically receive valid DHCP leases from `HQ-DHCP-SRV`.
- [x] End-to-end ICMP reachability is verified between London clients and HQ servers (`10.10.30.10` / `10.10.30.11`).
- [x] Startup configurations are saved on all devices and exported to `configs/`.
