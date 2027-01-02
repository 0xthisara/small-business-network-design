# TechNova Network – Testing and Verification Log

## 1. Project Information

| Field | Details |
|---|---|
| Project | TechNova Small Business Network Design and Implementation |
| Platform | Cisco Packet Tracer |
| Router | Cisco 2911 |
| Switches | Cisco 2960 |
| Testing Status | In Progress |

## 2. Connectivity Testing

| Test ID | Test Description | Source | Destination | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| T01 | Server connectivity | HR-PC1 | 192.168.40.10 | Successful ping | Successful | PASS |
| T02 | DNS resolution | HR-PC1 | www.technova.local | Name resolves | Successful | PASS |
| T03 | HTTP access | HR-PC1 | TechNova website | Website loads | Successful | PASS |
| T04 | HR same-VLAN connectivity | HR-PC1 | HR-PC2 / HR-PC3 | Successful ping | Successful | PASS |
| T05 | IT same-VLAN connectivity | IT-PC1 | IT-PC1 / IT-PC3 | Successful ping | Successful | PASS |
| T06 | Finance same-VLAN connectivity | FIN-PC1 | FIN-PC2 / FIN-PC3 | Successful ping | Successful | PASS |
| T07 | Inter-VLAN connectivity | HR-PC1 | IT-PC1 | Successful ping | Successful | PASS |
| T08 | Inter-VLAN connectivity | HR-PC1 | FIN-PC1 | Successful ping | Successful | PASS |
| T09 | Inter-VLAN connectivity | IT-PC1 | FIN-PC1 | Successful ping | Successful | PASS |
| T10 | Default gateway connectivity | HR-PC1 | 192.168.10.1 | Successful ping | Successful | PASS |
| T11 | Default gateway connectivity | IT-PC1 | 192.168.20.1 | Successful ping | Successful | PASS |
| T12 | Default gateway connectivity | FIN-PC1 | 192.168.30.1 | Successful ping | Successful | PASS |
| T13 | Default gateway connectivity | SRV-MAIN | 192.168.40.1 | Successful ping | Successful | PASS |

## 3. Configuration Verification

| Test ID | Verification | Command | Status |
|---|---|---|---|
| C01 | VLAN configuration | show vlan brief | PASS |
| C02 | Trunk configuration | show interfaces trunk | PASS |
| C03 | Router interfaces | show ip interface brief | PASS |
| C04 | DHCP assignments | show ip dhcp binding | PASS |
| C05 | Routing table | show ip route | PASS |

## 4. Simulation and Packet Flow Analysis

| Test ID | Test Description | Source | Destination | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| S01 | ICMP packet simulation | HR-PC1 | IT-PC3 | Packet successfully reaches destination | Request and reply successfully observed | PASS |
| S02 | Packet forwarding through router | SW1-MAIN | R1-TECHNOVA | Router receives and forwards traffic | Router successfully routed traffic between VLANs | PASS |

### Simulation Observations

- Observed ICMP Echo Request travelling from HR-PC1 to IT-PC3.
- Observed packet forwarding through SW1-MAIN and R1-TECHNOVA.
- Observed ICMP Echo Reply returning from IT-PC3 to HR-PC1.
- Verified bidirectional inter-VLAN communication.
- Confirmed the router performs Layer 3 routing between VLAN 10 and VLAN 20.

## 5. Network Security, ACL Verification and ACL Security Testing

### Security Policy

| Source Network | Destination Network | Expected Result |
|---|---|---|
| HR (VLAN 10) | IT (VLAN 20) | Blocked |
| HR (VLAN 10) | Finance (VLAN 30) | Blocked |
| HR (VLAN 10) | Server (VLAN 40) | Allowed |
| IT (VLAN 20) | Finance (VLAN 30) | Allowed |

### Test Results

| Test ID | Test Description | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| ACL-01 | HR-PC1 to IT-PC1 | Blocked | Destination unreachable | PASS |
| ACL-02 | HR-PC1 to FIN-PC1 | Blocked | Destination unreachable | PASS |
| ACL-03 | HR-PC1 to SRV-MAIN | Successful communication | 4 successful replies | PASS |
| ACL-04 | IT-PC1 to FIN-PC1 | Successful communication | 3 successful replies | PASS |

### ACL Verification

Command executed:

`show access-lists`

| ACL Rule | Match Count |
|---|---:|
| HR to IT – Deny | 8 |
| HR to Finance – Deny | 8 |
| HR to Any – Permit | 4 |

**Result:** Extended named ACL `HR-RESTRICTIONS` successfully restricts HR network access to the IT and Finance VLANs while permitting access to the server.

## 6. Issues and Troubleshooting

| Issue | Cause | Resolution |
|---|---|---|
| Native VLAN mismatch | Native VLAN differed between trunk endpoints | Configured VLAN 999 consistently |
| DNS resolution failure | DHCP pools did not specify DNS server | Added DNS server to DHCP pools |

## 7. Final Testing Summary

- Total tests: Pending
- Passed: Pending
- Failed: Pending
- Remaining: Pending
