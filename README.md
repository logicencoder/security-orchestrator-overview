# Security Orchestrator

![Security Orchestrator overview with threat posture, open findings by severity, devices to look at first, event ticker and intel feeds (lab copy, invented data)](assets/security-orchestrator-overview.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs around the clock on my own server and watches my real network and websites.

Security Orchestrator is a self-hosted, defensive vulnerability-management console for people who look after their own home or small-office network and their own websites. It finds the devices on the networks it is allowed to scan, lists their services and installed packages, matches them against a local copy of public vulnerability databases, confirms findings with safe checks and plans package upgrades that run only after two approvals. It never runs exploits: the Metasploit integration calls only the `check` command of a module. The screenshots show the console in its offline preview with invented demo data: a made-up small company with 56 devices, 16 websites and addresses from the ranges reserved for documentation. Only the public CVE records are real.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python, FastAPI on uvicorn, background workers in the same process |
| Data | SQLite (aiosqlite): one database for devices, findings and the audit log, one for vulnerability intelligence |
| Scanning tools | Kali Linux container with nmap, arp-scan, fping, nbtscan, avahi, ssh-audit, sslscan, whatweb, SNMP and SMB clients |
| Short-lived helpers | Separate containers per job for nuclei and web checks, and for Metasploit (`check` only) |
| Remote inventory | asyncssh (read-only package and host facts), WinRM for Windows |
| Console | Single-page app in plain JavaScript, SVG charts, live updates over Server-Sent Events, strict Content-Security-Policy (`script-src 'self'`) |
| Hardening | Non-root user, all Linux capabilities dropped except raw sockets for scanning, read-only root filesystem |
| Alerts | Telegram bot |

## Overview

The start page scores the whole network as one threat posture and shows tiles for open findings, critical plus high findings, findings that are on the CISA Known Exploited Vulnerabilities (KEV) list, findings with public exploit code, findings confirmed on the device and fixes waiting for approval. Below them are a stacked chart of open findings by severity, a list of the devices to look at first, exposed services counted per open port, the device and operating-system mix, the state of every intelligence feed, recent scans, the newest KEV entries and an event ticker that streams sign-ins and scan events as they happen. Every tile and list entry links to the filtered view behind it.

## Network and devices

![Network table: every device with address, hostname, vendor, type, operating system, services, risk and last seen (lab copy, invented data)](assets/security-orchestrator-network.png)

![Network topology map with devices grouped around the gateway and coloured by risk (lab copy, invented data)](assets/security-orchestrator-network-map.png)

![Device page, Overview tab: identity, risk gauge, open ports and recent timeline of an application server (lab copy, invented data)](assets/security-orchestrator-device.png)

![Device page, Services tab: every open port with software version, worst finding, state, first and last seen (lab copy, invented data)](assets/security-orchestrator-device-services.png)

![Device page, Vulnerabilities tab with severity, CVSS, EPSS and KEV badges (lab copy, invented data)](assets/security-orchestrator-device-vulnerabilities.png)

![Device page, Remediation tab with fix plans (lab copy, invented data)](assets/security-orchestrator-device-remediation.png)

![Device page, Timeline tab: scans, new findings and applied fixes (lab copy, invented data)](assets/security-orchestrator-device-history.png)

![Device page, Evidence tab with stored raw evidence per finding (lab copy, invented data)](assets/security-orchestrator-device-evidence.png)

The Network screen lists every device ever seen with IP address, hostname, MAC address and vendor, device type, operating system, number of services, risk and last-seen time, and switches between a sortable table and a topology map. Device names come from DNS, NetBIOS and mDNS; mDNS and UPnP announcements add the model, and the IEEE MAC registry fills in the vendor when nothing else does.

A device page has an identity block (operating system with accuracy, owner, criticality, tags, first and last seen), a risk panel with open findings per severity and the KEV count, and the list of open ports. Tabs show services, vulnerabilities, remediation, a timeline of every change and the stored evidence. A single device can be rescanned from its page. After the first authenticated scan the device's SSH host key is pinned; if a later scan sees a different key, it reads nothing from that host and logs a host-key mismatch.

## Vulnerabilities

![Vulnerabilities table, worst first, with filters for status, confidence, EPSS and source (lab copy, invented data)](assets/security-orchestrator-vulnerabilities.png)

![CVE detail for CVE-2021-41773: description, scores, exploits and Metasploit modules, affected devices and references (lab copy, invented data)](assets/security-orchestrator-cve-detail.png)

Every finding on every device sits in one table, worst first. The list can be searched by title, CVE, device or IP and filtered by status, confidence, EPSS probability (10, 50 or 90 percent and more) and source: version match, NSE check, safe exploit check, web, TLS, authenticated inventory or default credentials. Quick filters show only critical, high, medium or low findings, known-exploited ones, ones with public exploits, and ones that have or still lack a vendor fix.

Each row shows CVSS, the EPSS probability, badges for KEV, exploit available and fix available, a confidence level (confirmed, probable or possible) and a status. A finding moves through open, verified, remediation planned, patching, patched and verified fixed. It can also be marked regressed, accepted risk (with a reason and an end date) or false positive, and it is closed as not observed when a later scan no longer sees it. Clicking a row opens a drawer with the affected and fixed versions, why it was flagged, the evidence, its history, fix plans and, for exposed services such as Telnet, open databases or UPnP, a "What to do" section with steps for the kind of device it is on (router, receiver, appliance, Windows or Linux). Every CVE id links to a CVE page with its description, scores, a timeline, the devices on the network that have it, public exploits and Metasploit modules, affected product versions, Debian and Ubuntu fixes, and references.

## Scans

![Scans screen: one-button full assessment and live progress of a running scan, stage by stage (lab copy, invented data)](assets/security-orchestrator-scans.png)

![Scans screen, Advanced: single-purpose scan profiles next to the live progress (lab copy, invented data)](assets/security-orchestrator-scans-advanced.png)

One button starts a full assessment of the selected network. It runs 17 stages in order: find devices, names, operating systems, topology, device types, service inventory, safe NSE checks, SMB exposure, SSH exposure, database exposure, default credentials, web checks, authenticated inventory, CVE correlation, NSE verification, safe exploit check and a summary. Live progress shows the current stage. A stage that cannot run (no credential, no pinned host key, a helper container missing) is recorded as a coverage gap instead of failing the scan, and an error fails only its own stage.

Targets must lie inside the networks allowed in the settings; the worker checks this again before every stage, and one scan covers at most 256 addresses unless the owner raises the limit. The person starting a scan has to tick that they own the network or have permission to scan it. Only one network scan runs at a time. Authenticated inventory reads installed packages over SSH from at most 32 hosts per scan, and only from hosts with a saved credential and a pinned host key. The default-credential and Metasploit check stages are off until an admin switches them on. An advanced form runs single steps, such as discovery only or a web check, and the scan history lists every job with network, targets, start time, duration and who started it, with a button to run it again.

## Websites

![Websites screen: registered sites with passive check findings and how to fix them (lab copy, invented data)](assets/security-orchestrator-websites.png)

The Websites screen checks registered sites and tells their owners how to fix what it finds. A passive check sees only what an ordinary browser visit sees: at most 8 requests, one second apart, to the home page, the plain-HTTP address and `security.txt`, plus the TLS certificate. Nothing is posted and no paths are guessed. Active checks send test requests and refuse to run until an admin has recorded a written authorisation for that exact site. Active checks of internet sites can leave through a VPN with a kill switch, so they never come from the owner's own address. A running check shows which step it is on. Each result can be exported as a printable disclosure report in English or Slovak.

## Remediation

![Remediation: fixable findings and fix plans with approval, dry run and apply steps (lab copy, invented data)](assets/security-orchestrator-remediation.png)

Findings with a vendor fixed version are listed as fixable, each with the target package version. A plan names the package, the current and the target version. It needs a first approval, then a dry run in which the device's package manager simulates the upgrade and the exact command is shown, then a second approval tied to the plan's hash before it is applied. Only apt/dpkg hosts are supported, and only a fixed set of apt commands can be sent, never a free-form command. A snapshot of the installed versions is kept so the upgrade can be rolled back, nothing is rebooted, and a retest confirms the fix. Remediation is off until an admin switches it on.

## Intel feeds and CVE browser

![Intel feeds: every offline feed with status, last update and record count (lab copy, invented data)](assets/security-orchestrator-intel.png)

![CVE browser, CVEs present on the network, with tabs for known exploited and latest CVEs (lab copy, invented data)](assets/security-orchestrator-cves.png)

Findings are matched offline against feeds stored on the machine: CISA KEV, FIRST EPSS, NVD, the CVE.org list, Exploit-DB, the Metasploit module index, Ubuntu security notices and OVAL data, the Debian security tracker, Red Hat VEX, OSV advisories for nine package ecosystems, the CPE dictionary and the IEEE MAC vendor registry. Distribution data supplies the fixed package versions, so backported patches are not reported as vulnerable. The Intel feeds screen shows each source's status, last successful sync, freshness against its expected interval, next sync and record count, and syncs one or all sources on request. A full sync runs every 12 hours, and the network is re-matched against new data every 6 hours without a new scan.

The CVE browser has three tabs: known exploited (KEV), latest CVEs and CVEs present on the network. It searches by CVE id, vendor or product, filters KEV entries used in ransomware, and shows for each CVE the date added, the KEV due date, CVSS, EPSS and whether a device on the network is affected.

## Reports, alerts and settings

![Reports: frozen snapshots with SHA-256 and download formats (lab copy, invented data)](assets/security-orchestrator-reports.png)

![Settings: owner feature switches, scan scope, transport, tool readiness, roles, Telegram alerts and VPN (lab copy, invented data)](assets/security-orchestrator-settings.png)

![Audit log of every action with actor, target and result (lab copy, invented data)](assets/security-orchestrator-audit.png)

A report is a frozen snapshot of the whole network, one address range or one device, stored with its SHA-256, and can be downloaded as HTML, JSON, CSV or SARIF; the content never changes after creation. A Telegram bot sends one message per scan or intel sync: new critical, high or known-exploited findings on real devices (lab findings excluded), new KEV entries, and newly published CVEs above a chosen CVSS score.

Settings show the allowed scan networks, tool readiness, credential references (keys and passwords never reach the browser), session settings, the VPN and alert configuration, and the owner switches for active scans, safe NSE scripts, nuclei, Metasploit checks, default credentials, web egress, remediation and WinRM. Switches apply to the next scan without a restart. Users have one of four roles (viewer, analyst, operator, admin); sessions expire after 2 hours idle or 8 hours in total, and sign-in is limited to 5 attempts per user per minute. Sign-ins, scans, website checks, approvals and every switch change are written to the audit log, which has its own screen.

---

Private code: [security-orchestrator](https://github.com/logicencoder/security-orchestrator)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
