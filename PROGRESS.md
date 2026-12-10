# Progress Tracker

**Last updated:** 2026-12-10

Legend: ✅ Complete · 🟡 In progress · ⚪ Not started · ⛔ Blocked

---

## Objective 1.1 — Diagnose interface and cable (copper and fiber) issues

> Diagnose interface and cable (copper and fiber) issues such as collisions, errors, mismatched duplex, speed, distance, interface, signal levels, pin out, and cable types.

| Item | Status | Notes |
|---|---|---|
| Conceptual assessment | ✅ Complete | Theory reviewed before practical work began |
| Exercise 1 — Interface states (administrative shutdown and recovery) | ✅ Complete | Packet Tracer, 2960 + PC. See [lab guide](objectives/1.1-interface-and-cable-troubleshooting/lab-guide.md#exercise-1--interface-states) |
| Exercise 1 — Packet Tracer lab file | ✅ Added | [`resources/CCNA-1.1-Interface-Troubleshooting.pkt`](objectives/1.1-interface-and-cable-troubleshooting/resources/CCNA-1.1-Interface-Troubleshooting.pkt) |
| Exercise 1 — Screenshot evidence | 🟡 In progress | Topology screenshots added: switch port amber, then both ends green (no OS clock in either). Baseline CLI screenshots added with OS clock (ex01-03, ex01-04). Shutdown-state screenshots added (ex01-06, ex01-07). Recovery screenshots added (ex01-08, ex01-09). Still needed: post-recovery counters with interface resets |
| Exercise 1 — Baseline output capture (`show interfaces status`, pre-fault `show interfaces fa0/1`) | ✅ Complete | Captured in re-run 2026-12-10 with OS clock visible; up/up, full duplex, 100 Mb/s, no errors |
| Exercise 1 — Post-recovery verification output | 🟡 Nearly complete | Re-run captured up/up and connected (ex01-08, ex01-09). Still needed: counters section with interface resets |
| Physical-layer fault isolation (down/down causes) | ⚪ Not started | Known-good cable / device / port substitution tests discussed, **not performed** |
| Remaining 1.1 topics (collisions, errors, duplex, speed, distance, signal levels, pin-out, cable types, fiber) | ⚪ Not started | Exercises will be defined as they are performed |
| Troubleshooting notes | 🟡 In progress | Reflects Exercise 1 and the down/down discussion only |
| Final lab report (`incident-report.md`) | ⚪ Not started | Written when the objective's exercises are complete |
| Video demonstration script | ⚪ Not started | Written when the objective's exercises are complete |

---

## All objectives

| # | Objective | Status |
|---|---|---|
| **1.0** | **Network Infrastructure and Connectivity (25%)** | |
| 1.1 | Diagnose interface and cable (copper and fiber) issues | 🟡 In progress |
| 1.2 | Describe the role and function of hypervisors, virtual machines, and containers | ⚪ Not started (placeholder folder) |
| 1.3 | Troubleshoot IPv4 address configuration, assignment, and subnetting | ⚪ Not started |
| 1.4 | Troubleshoot IPv6 address configuration, assignment, and prefix sizing | ⚪ Not started |
| 1.5 | Describe wireless principles | ⚪ Not started |
| 1.6 | Troubleshoot wired and wireless client connectivity | ⚪ Not started |
| 1.7 | Troubleshoot DHCPv4 client, server, and relay on IOS devices | ⚪ Not started |
| **2.0** | **Switching and Network Access (25%)** | |
| 2.1 | Configure network infrastructure connectivity (switch-to-switch and switch-to-router) | ⚪ Not started |
| 2.2 | Configure Layer 2 switch port attributes for edge-host connectivity | ⚪ Not started |
| 2.3 | Validate the accuracy of network documentation using CDP and LLDP | ⚪ Not started |
| 2.4 | Troubleshoot basic L2/L3 connectivity and device operations using show commands, ping, traceroute, and packet capture | ⚪ Not started |
| 2.5 | Configure Rapid PVST+ | ⚪ Not started |
| **3.0** | **IP Routing (20%)** | |
| 3.1 | Interpret a routing table to identify the next hop | ⚪ Not started |
| 3.2 | Troubleshoot IPv4 and IPv6 static routing | ⚪ Not started |
| 3.3 | Configure single-area OSPFv2 and OSPFv3 | ⚪ Not started |
| 3.4 | Interpret the operational status of FHRPs (HSRP and VRRP) | ⚪ Not started |
| **4.0** | **Network Services and Security (20%)** | |
| 4.1 | Configure local usernames and AAA client (TACACS+ and RADIUS) | ⚪ Not started |
| 4.2 | Manage configuration and software files with SFTP/SCP | ⚪ Not started |
| 4.3 | Configure NAT/PAT on IOS XE routers | ⚪ Not started |
| 4.4 | Diagnose issues with DNS records | ⚪ Not started |
| 4.5 | Describe IPsec remote access and site-to-site VPNs | ⚪ Not started |
| 4.6 | Configure IPv4 ACLs | ⚪ Not started |
| 4.7 | Configure Layer 2 security features | ⚪ Not started |
| **5.0** | **AI, and Network Operations and Management (10%)** | |
| 5.1 | Describe the role of agentic AI in network operations | ⚪ Not started |
| 5.2 | Select a prompt to send to a generative AI system to support network operations | ⚪ Not started |
| 5.3 | Describe network management approaches | ⚪ Not started |
| 5.4 | Describe the function of SNMP | ⚪ Not started |
| 5.5 | Use configuration management mechanisms such as Ansible | ⚪ Not started |
| 5.6 | Interpret syslog message content, severity levels, and facilities | ⚪ Not started |

Objective wording is taken from the Cisco 200-301 CCNA v2.0 exam topics document (abbreviated in places).
