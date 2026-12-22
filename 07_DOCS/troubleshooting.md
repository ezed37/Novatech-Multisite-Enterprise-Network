# Troubleshooting Log — NovaTech Solutions Ltd Multi-Site Network

**Scope:** HQ (Dubai) and Branch (London) Packet Tracer simulation (`203.0.113.0/30` WAN link, centralized `HQ-DHCP-SRV` in HQ VLAN 30 `10.10.30.0/28`, DHCP relay via `ip helper-address`, excluding advanced security such as ACLs, VPNs, and firewalls).

## Summary of Resolved Issues

| #   | Symptom                                                          | Root Cause                                                                                   | Fix Applied                                                                                         | Verification                               |
| :-- | :--------------------------------------------------------------- | :------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- | :----------------------------------------- |
| 1   | Extra `serverPool` (`0.0.0.0` GW, `10.10.30.0`) on `HQ-DHCP-SRV` | Default/overlapping pool entry could not be removed in PT GUI                                | Repurposed/isolated to non-overlapping test settings (`10.10.30.14`, max 1) and toggled DHCP Off/On | `POOL_HQ_*` and `POOL_LON_*` stayed active |
| 2   | `LON-PC1` / `LON-PC2` DHCP request failed across WAN             | NAT/PAT overload (`ip nat inside`/`outside`) on routers interfered with cross-WAN DHCP relay | Removed NAT/PAT configurations on `HQ-R1` and `LON-R1`                                              | DHCP leases and reachability succeeded     |

## Detailed Incident Notes

### 1. NAT/PAT Overload vs. Cross-WAN DHCP Relay (Final Blocker)

- **Observation:** Even with matching DHCP pools (`POOL_LON_USERS`, `POOL_LON_MGMT_IT`) and valid routing tables, `LON-PC1` received `DHCP request failed`. Simulation PDU inspection at `HQ-DHCP-SRV` showed inbound discovery traffic arriving with `Serial0/0/0` source context (`203.0.113.2`) and no outbound reply.
- **Resolution:** Removed NAT/PAT overload configurations on both `HQ-R1` and `LON-R1` for this lab build.
- **Production Follow-Up:** If NAT/PAT overload is re-enabled in a real deployment or later lab iteration, exempt inter-site RFC1918 traffic (`10.10.0.0/16` <-> `10.20.0.0/16`) from translation using a route-map/ACL match so relay signaling is not disrupted.

## Quick Diagnostic Commands

```cisco
show ip interface brief
show ip route
show interfaces trunk
show ip dhcp binding
```
