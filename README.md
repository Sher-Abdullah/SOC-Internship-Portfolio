# SOC Internship – Week 1

## Wazuh SIEM Deployment and Configuration

### Project Overview
This repository contains my first SOC Internship task, focused on Wazuh SIEM deployment and configuration.

### Objectives
- Wazuh SIEM installation and configuration.
- Wazuh Dashboard access.
- Windows 10 agent integration.
- Ubuntu Server agent integration.
- Endpoint security monitoring.
- File Integrity Monitoring (FIM) configuration and validation.

### Lab Environment
- SIEM: Wazuh
- Virtualization: Oracle VirtualBox
- Endpoints: Windows 10 and Ubuntu Server
- Supporting Environment: Kali Linux

### Documentation
The complete project report, including implementation steps, explanations and practical evidence, is available in the PDF file uploaded to this repository.

### Learning Outcomes
Developed practical knowledge of SIEM deployment, endpoint monitoring, Wazuh agent management, and File Integrity Monitoring.

### Internship Task
**Week:** 01  
**Project:** Wazuh SIEM Deployment and Configuration

# pfSense Firewall with pfBlockerNG: GeoIP Blocking, DNSBL Filtering and Admin Access Control

**ITSimplera Solutions | SOC Internship | Week 2, Task 2**

| | |
|---|---|
| **Author** | Sher Abdullah |
| **Registration No.** | ITCSB-B02-1158 |
| **Role** | SOC Intern (Blue Team) |
| **Task Type** | Setup + Exploration |
| **Difficulty** | Beginner |
| **Released / Deadline** | 10 Dec 2026 / 17 Dec 2026 |

## Overview

This project deploys a **pfSense CE 2.7.2** firewall in VirtualBox and protects a Windows 10 client on an isolated LAN. The **pfBlockerNG-devel** package adds country blocking and website filtering, and the WebGUI is limited to one administrator PC.

## Objectives

1. Deploy pfSense as a virtual firewall.
2. Connect a Windows 10 client and fix DNS.
3. Install pfBlockerNG-devel.
4. Block traffic to a selected country (Netherlands) with GeoIP.
5. Block facebook.com and chatgpt.com with DNSBL.
6. Restrict WebGUI access to a single administrator PC.
7. Validate each control from the client.
8. Monitor alerts, statistics and logs in pfBlockerNG.

## Lab Environment

| Component | Detail |
|---|---|
| Firewall | pfSense CE 2.7.2-RELEASE (amd64) |
| Package | pfBlockerNG-devel 3.2.0_20 |
| Hypervisor | Oracle VirtualBox |
| Client | Windows 10 VM |
| GeoIP database | MaxMind GeoLite2 (free account) |
| DNS | Unbound DNS Resolver (python mode for DNSBL) |

### Addressing

| Item | Address |
|---|---|
| WAN (em0) | DHCP, bridged |
| LAN (em1) | 10.0.0.1/24 |
| Admin PC (Windows 10) | 10.0.0.50 |
| Unauthorized test PC | 10.0.0.60 |
| DNSBL virtual IP | 10.10.10.1 |

### Topology

```
Internet --- [ WAN em0 | pfSense + pfBlockerNG | LAN em1 10.0.0.1/24 ] --- Windows 10 (10.0.0.50)
```

## What Was Configured

### 1. GeoIP blocking (Netherlands)
- Added a MaxMind GeoLite2 account and license key in pfBlockerNG.
- Selected NL in the Europe GeoIP list.
- Set List Action to **Deny Outbound** with logging enabled.
- pfBlockerNG created the rule `pfB_Europe_v4`.

### 2. DNSBL website filtering
- Created the custom group `SOCCustomBlocklist` with Action **Unbound**.
- Blocked: `facebook.com`, `www.facebook.com`, `chatgpt.com`, `www.chatgpt.com`.
- Used DNSBL virtual IP `10.10.10.1`.

### 3. Administrator access control
- One firewall rule blocks WebGUI (TCP 80) from every LAN address except `10.0.0.50`, using **Invert match** on the source.
- Blocked attempts are logged.

## Test Results

| Test | Command / Action | Result |
|---|---|---|
| GeoIP | `ping ftp.nluug.nl` (Netherlands) | Request timed out (blocked) |
| Control | `ping 8.8.8.8` | Replies received |
| DNSBL | `nslookup facebook.com` | `0.0.0.0` |
| DNSBL | `nslookup chatgpt.com` | `10.10.10.1` |
| Admin PC | `Test-NetConnection 10.0.0.1 -Port 80` from 10.0.0.50 | `True` |
| Other PC | Open WebGUI from 10.0.0.60 | Timed out, logged as "Block Other WebGUI" |

## Challenges and Fixes

| Problem | Fix |
|---|---|
| DNS "Query refused" then "Server failed" | Added a LAN access list, set upstream DNS 8.8.8.8 and 1.1.1.1, enabled forwarding, turned off DNSSEC |
| MaxMind email link refused to connect | Opened the link through a VPN |
| WebGUI blocked even for the admin PC | Block rule came before the allow rule; replaced both with one inverted block rule and checked with `pfctl -sr` |
| Facebook still reachable in the browser | Turned off Edge Secure DNS, which bypassed the pfSense resolver |

## Monitoring

- **Firewall > pfBlockerNG > Reports > Alerts:** blocked connections with country and rule name
- **Reports > IP Block Stats / DNSBL Block Stats:** totals and top blocked sources
- **Logs:** `dnsbl.log` and the pfSense firewall log

## Security Notes

- Never publish the MaxMind license key or Account ID.
- Use a strong, unique administrator password and HTTPS for the WebGUI.
- Take a VM snapshot before changing firewall rules.
- Keep pfBlockerNG feeds and the MaxMind database updated.

## Report

The full step-by-step report with 73 explained screenshots is in this repository:

- `Week 2 Task 2 pfSense Firewall Report Sher Abdullah.pdf`
- `Week 2 Task 2 pfSense Firewall Report Sher Abdullah.docx`

## References

- [pfSense Documentation](https://docs.netgate.com/pfsense)
- [pfBlockerNG Documentation](https://docs.netgate.com/pfsense/en/latest/packages/pfblocker.html)
- [MaxMind GeoLite2](https://www.maxmind.com/en/geolite2/signup)
- [VirtualBox Manual](https://www.virtualbox.org/manual)

## Author

**Sher Abdullah** | Blue Team SOC Intern | ITSimplera Solutions
