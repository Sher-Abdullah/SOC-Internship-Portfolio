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



# Malware Incident Response Lab (EICAR) - SOC Internship Week 03

**Intern:** Sher Abdullah (ITCSB-B02-1158), Blue Team SOC Intern
**Program:** ITSimplera Institute, SOC Internship Program, Batch 02
**Task issued:** 19 December 2026 | **Deadline:** 26 December 2026

> **Safety notice:** all testing was done in an isolated virtual lab using only the harmless **EICAR** antivirus test file. No real malware was downloaded, executed or handled, and nothing was tested on personal or production systems.

## Overview

This project builds an isolated blue-team lab and shows how a malware test event is detected, analysed and handled across several security layers. The incident was then handled with the six phases of **NIST SP 800-61 Rev. 2**.

| Layer | Tool | Role |
|---|---|---|
| Network | pfSense 2.7.2 CE with Snort 2.9.20 (IDS, later IPS) | Gateway, traffic inspection, blocking |
| SIEM | Wazuh 4.14.11 (all-in-one OVA) | Alerts, FIM events, custom rules, MITRE tagging |
| Endpoint | Ubuntu 26.04.1 LTS with Wazuh agent, FIM and ClamAV 1.5.5 | Test host |

## Lab architecture

All machines run in Oracle VM VirtualBox. Ubuntu and Wazuh share the internal network "Lan segment" (10.0.0.0/24) behind pfSense.

| Machine | Address | Role |
|---|---|---|
| pfSense | WAN 10.0.2.15 (NAT), LAN 10.0.0.1 | Gateway, DHCP, Snort |
| Wazuh server | 10.0.0.101 | Manager, Indexer, Dashboard |
| Ubuntu client | 10.0.0.100 | Agent, FIM, ClamAV, EICAR test |

## What was done

1. **Lab setup:** pfSense gateway, Snort installed with GPLv2 Community, ET Open, Feodo Tracker and OpenAppID rules, IDS on the LAN interface.
2. **Wazuh:** all-in-one server, agent on Ubuntu, File Integrity Monitoring (real time) on `~/malware-samples` and `/tmp`.
3. **ClamAV integration:** scan log read by the Wazuh agent, custom rules 100010 and 100011 (level 12).
4. **EICAR test:** three official test files downloaded, hashed (MD5 and SHA-256) and scanned.
5. **Network detection:** custom Snort rules 9000001 (DNS lookup) and 9000002 (HTTP request), added because the HTTPS download is invisible to stock rules.
6. **Analysis:** evidence collection, detection timeline, IOCs, IOAs and MITRE ATT&CK mapping (T1105, T1071.001, T1059.004, T1204.002, T1070.004).
7. **Incident response (NIST SP 800-61 Rev. 2):** preparation, detection and analysis, containment (Snort IPS block and host isolation), eradication, recovery and post-incident review.

## Key results

- Wazuh FIM recorded each file creation in real time.
- ClamAV and Wazuh rule 100011 detected `Eicar-Test-Signature` about **15 min 52 s** after the first file arrived, because the scan was run by hand.
- Snort custom rules caught the DNS lookup and the HTTP request. Stock rules saw nothing in the HTTPS transfer.
- Snort IPS blocked the download server (89.238.73.97) while the client kept normal internet access.
- Host isolation lasted about 46 minutes, and the Wazuh agent resumed reporting after reconnection.
- Wazuh does not inherit the MITRE tag from a parent rule, so the tag was added to rule 100011 itself.

## Repository contents

```
.
├── README.md
├── report/
│   ├── Week 03 Malware Incident Response Report.pdf
│   └── Week 03 Malware Incident Response Report.docx
├── configs/
│   ├── ossec.conf.snippet.xml     # FIM directories and ClamAV localfile entry
│   ├── local_rules.xml            # Wazuh custom rules 100010 and 100011
│   └── custom.rules               # Snort custom rules 9000001 and 9000002
├── evidence/
│   ├── clamscan.log
│   ├── hashes_md5.txt
│   ├── hashes_sha256.txt
│   ├── file_listing.txt
│   ├── collected_at_utc.txt
│   └── snort_logs_2026-12-23-09-14-32_em1.tar.gz
└── screenshots/                   # optional, all figures are also in the report
```

## Indicators (summary)

| Type | Value |
|---|---|
| SHA-256 (eicar.com, eicar.com.txt) | `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f` |
| MD5 (eicar.com, eicar.com.txt) | `44d88612fea8a8f36de82e1278abb02f` |
| SHA-256 (eicar_com.zip) | `2546dcffc5ad854d4ddc64fbf056871cd5a00f2471cb7a5bfd4ac23b6e9eedad` |
| MD5 (eicar_com.zip) | `6ce6f415d8475545be5ba114f208b0ff` |
| Domain and IP | secure.eicar.org, 89.238.73.97 |

These are public values for a harmless test file.

## Reproduce the test

Only do this in an isolated lab.

1. Build the three VMs and the network above.
2. Install Snort on pfSense, the Wazuh server, and the Wazuh agent and ClamAV on Ubuntu.
3. Apply the files in `configs/` (agent `ossec.conf` additions, `local_rules.xml` on the Wazuh server, `custom.rules` in Snort), then restart the services.
4. Download the EICAR files into the monitored folder, run `sudo clamscan -r --infected -l /var/log/clamav/clamscan.log <folder>` and review the alerts in Wazuh and Snort.

The full step-by-step guide, with screenshots and the command reference, is in the report.

## Recommendations (from the report)

- Enable real-time scanning (clamd) and scheduled scans.
- Add DNS and domain blocking and threat-intelligence feeds, and consider TLS inspection.
- Add MITRE tags to every custom rule.
- Add command auditing (auditd or Wazuh command monitoring).
- Use Wazuh active response, and shorten the agent disconnection timeout.
- Store evidence outside the affected host.

## References

- NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide
- MITRE ATT&CK (attack.mitre.org)
- Wazuh documentation (documentation.wazuh.com)
- Snort and pfSense documentation (docs.netgate.com)
- ClamAV documentation (docs.clamav.net)
- EICAR test file (eicar.org)

## License and use



# Week 04: Advanced Malware Analysis & Incident Response

**Case study:** RemcosRAT (Remote Access Trojan)
**Program:** SOC Internship, ITSimplera Institute
**Author:** Sher Abdullah, Blue Team SOC Intern

> **Safety note:** No live malware was downloaded, executed or handled. Remcos behavior was studied from public sources. Hands-on static analysis used a verified, benign copy of PuTTY.

## Objectives

- Build an isolated malware-analysis lab with snapshot rollback
- Practice static and behavioral analysis tools safely
- Study RemcosRAT behavior from a public sandbox report
- Map the behavior to MITRE ATT&CK
- Prepare IOCs/IOAs, an incident response plan and security controls

## Lab Architecture

| Component | Role | Settings |
|---|---|---|
| Oracle VirtualBox | Virtualization | Host with 16 GB RAM |
| Windows 10 VM | Windows behavior analysis | 4 GB RAM, 2 CPUs, 50 GB disk |
| REMnux VM | Linux static analysis | 3 GB RAM, 2 CPUs |
| Internal network `malware-lab` | Isolation | No internet, no host access, no shared folders |
| Snapshots | Rollback | `Clean-Isolated` on both VMs |

## Tools

| Tool | Use in this task |
|---|---|
| ExifTool | File metadata of `putty.exe` |
| PEcheck | PE structure, hashes and entropy |
| Ghidra | Imports, strings and entry point |
| Process Explorer | Process path and parent |
| Process Monitor | File activity of Notepad |
| Regshot | Detection of a harmless test Run key |
| Netstat | Ports and connections |
| Volatility 3 | Help screen reviewed only (no memory image analyzed) |
| ANY.RUN | Public report read only |

## Static Analysis Results (benign `putty.exe`)

| Item | Result |
|---|---|
| Architecture | 64-bit PE32+, AMD64, Windows GUI |
| Linker version | 14.0 |
| Entropy | Overall 6.93, `.text` 6.45, `.rsrc` 7.83 |
| Imports | File, pipe, mutex and registry functions |
| Verdict | Hash matches the official PuTTY checksum; no clear sign of malicious behavior in what was checked |

## RemcosRAT Findings (from public sources)

- Drops an executable and starts from another location
- Changes autorun registry values for persistence
- Writes keylogger-like log files
- Makes DuckDNS queries and triggers Remcos TLS (JA3) alerts

## MITRE ATT&CK Mapping

| Tactic | Technique | Basis |
|---|---|---|
| Execution | T1204.002 Malicious File | Sandbox report |
| Execution | T1059.001 PowerShell | Separate campaign (Trellix) |
| Persistence | T1547.001 Registry Run Keys | Sandbox report, MITRE |
| Defense Evasion | T1055 Process Injection | MITRE |
| Discovery | T1082 System Information Discovery | Sandbox report, MITRE |
| Discovery | T1012 Query Registry | Sandbox report, MITRE |
| Collection | T1056.001 Keylogging | Sandbox report, MITRE |
| Collection | T1113 Screen Capture | MITRE |
| Command and Control | T1568 Dynamic Resolution | Sandbox report, MITRE |
| Command and Control | T1573.002 Encrypted Channel | Sandbox report, MITRE |
| Command and Control | T1571 Non-Standard Port | Sandbox report |

## Incident Response

The plan covers six phases: Preparation, Detection and Analysis, Containment, Eradication, Recovery and Post-Incident Activity.

## Recommended Controls

EDR, application control, SIEM alerts, file-integrity monitoring, email sandboxing, outbound-traffic monitoring, patching and macro restrictions, user awareness and MFA. These are recommendations and were not deployed in this lab.

## Report

The full report with screenshots is in [`Week4_Report_Sher_Abdullah.pdf`](Week4_Report_Sher_Abdullah.pdf).

## Limitations

- The case findings mentioned in the task brief were not supplied.
- No live Remcos sample was analyzed, so behavior findings rely on public sources.

## References

- [ANY.RUN report](https://any.run/report/ea8020c029ee419c056c1b3c078441c9e5389ec02ec28dbac371d728c1508768/138b2457-9a1e-4c93-bce5-5f614c79f832)
- [MITRE ATT&CK: Remcos (S0332)](https://attack.mitre.org/software/S0332/)
- [Trellix research on fileless Remcos](https://www.trellix.com/content/mainsite/en-us/blogs/research/unmasking-the-hidden-threat-inside-a-sophisticated-excel-based-attack-delivering-fileless-remcos-rat.html)
- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)

Educational work for the ITSimplera SOC Internship Program. Use only in isolated lab environments.
