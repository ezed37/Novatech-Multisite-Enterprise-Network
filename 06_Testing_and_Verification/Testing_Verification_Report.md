# Testing & Verification Results

**Project:** NovaTech Solutions Ltd Multi-Site Enterprise Network (Dubai HQ <-> London Branch over `203.0.113.0/30` Serial WAN).  
**Baseline Scope Note:** Advanced security controls (ACLs, VPNs, firewalls) are out of scope. NAT/PAT overload was removed from `HQ-R1` and `LON-R1` during validation after cross-WAN DHCP relay testing.

## 1. HQ Switch VLAN Verification

![HQ SW1 VLAN Brief](01_HQ-SW1_VLAN_BRIEF.png)

- **Expected:** HQ VLANs (`10`, `20`, `30`, and native/management VLANs) exist and are active on `HQ-SW1`.

## 2. Routing Table Verification (London Branch Router)

![London R1 IP Route](02_LON-R1_IP%20ROUTE.png)

- **Expected:** `LON-R1` holds connected sub-interface routes (`10.20.10.0/26`, `10.20.20.0/28`), WAN transit (`203.0.113.0/30`), and static routes to HQ subnets (`10.10.10.0/26`, `10.10.20.0/28`, `10.10.30.0/28` via `203.0.113.1`).

## 3. London Switch Trunk Verification

![London SW1 Interface Trunk](03_LON-SW1_INTERFACE_TRUNK.png)

- **Expected:** 802.1Q trunking is active on the uplink with allowed VLANs (`110`, `120`, `199`) permitted.

## 4. End-to-End Connectivity (London PC2 to HQ DHCP Server)

![Ping LON-PC2 to HQ-DHCP](04_PING_LON-PC2_to_HQ-DHCP.png)

- **Expected:** Cross-WAN ICMP reachability from `LON-PC2` to `HQ-DHCP-SRV` (`10.10.30.10`) succeeds with 0% packet loss.

## 5. Application Layer Verification (FTP File Server)

![FTP File Server Test](05_FTP_FILE_SERVER_TEST.png)

- **Expected:** Client can reach and authenticate/interact with the HQ file/FTP service across the WAN link.

## Summary Matrix

| ID    | Artifact                         | Scope                            | Status |
| :---- | :------------------------------- | :------------------------------- | :----- |
| TV-01 | `01_HQ-SW1_VLAN_BRIEF.png`       | HQ VLAN database                 | PASS   |
| TV-02 | `02_LON-R1_IP ROUTE.png`         | Branch static & connected routes | PASS   |
| TV-03 | `03_LON-SW1_INTERFACE_TRUNK.png` | Branch 802.1Q trunking           | PASS   |
| TV-04 | `04_PING_LON-PC2_to_HQ-DHCP.png` | Cross-WAN reachability           | PASS   |
| TV-05 | `05_FTP_FILE_SERVER_TEST.png`    | File/FTP service check           | PASS   |
