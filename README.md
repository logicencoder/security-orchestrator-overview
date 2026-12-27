# Security Orchestrator

![Security Orchestrator overview with threat posture, open findings by severity, devices to look at first, event ticker and intel feeds (lab copy, invented data)](assets/security-orchestrator-overview.png)

I needed a utility for scanning vulnerabilities, to make my infrastructure as secure as it can be. And it works well: my machines are even more secure than before. If I did not have this, I would have to patch everything manually.

Vulnerabilities and breaches are happening every day, and there are more and more of them. This is quite an effective way to fight it, both for finding what is dangerous and for patching it.

Security Orchestrator is for people who look after their own home or small office network and their own websites. It finds the devices, looks at what runs on them, compares it with public databases of vulnerabilities and tells you what to fix first. Where it can, it also prepares the fix. It only defends, it never attacks anything.

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs around the clock on my own server and watches my real network and websites.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python, FastAPI |
| Data | SQLite |
| Scanning tools | Nmap and other Kali Linux tools, nuclei, Metasploit |
| Packaging | Docker |
| Console | JavaScript, SVG charts |
| Alerts | Telegram bot |

## Overview

One page tells you how you stand. There is a score for the whole network, and next to it how many problems are open, how many are serious, how many are already used in real attacks (the CISA KEV list), how many have a public exploit, how many were confirmed on the device and how many fixes are waiting for you.

Below that is the most practical part, the devices to look at first. You also see what is open to the network, whether the vulnerability databases are fresh, the last scans and what is happening right now. Every number can be clicked and opens the list behind it.

## Network and devices

![Network table: every device with address, hostname, vendor, type, operating system, services, risk and last seen (lab copy, invented data)](assets/security-orchestrator-network.png)

You cannot protect what you do not know about. The Network screen lists every device that was ever seen, with its address, name, vendor, type, system, services, risk and when it was last there. The names are found automatically, from DNS, NetBIOS, mDNS and UPnP, and the vendor from the MAC address.

![Network topology map with devices grouped around the gateway and coloured by risk (lab copy, invented data)](assets/security-orchestrator-network-map.png)

The same network can be drawn as a map, with colours by risk.

![Device page, Overview tab: identity, risk gauge, open ports and recent timeline of an application server (lab copy, invented data)](assets/security-orchestrator-device.png)

When you open a device, you get everything about it in one place: what it is, whose it is, how important it is, how many problems it has and which ports are open. You can scan just this one again after you change something.

![Device page, Services tab: every open port with software version, worst finding, state, first and last seen (lab copy, invented data)](assets/security-orchestrator-device-services.png)

Services shows every open port with the program and version behind it and the worst problem found there.

![Device page, Vulnerabilities tab with severity, CVSS, EPSS and KEV badges (lab copy, invented data)](assets/security-orchestrator-device-vulnerabilities.png)

Vulnerabilities is the list of problems of this one device, with their scores and marks.

Remediation has the plans for fixing it.

Timeline remembers what changed and when: scans, new problems and fixes that were applied.

![Device page, Evidence tab with stored raw evidence per finding (lab copy, invented data)](assets/security-orchestrator-device-evidence.png)

Evidence keeps the raw output for each finding, so you do not have to take the app's word for it.

## Vulnerabilities

![Vulnerabilities table, worst first, with filters for status, confidence, EPSS and source (lab copy, invented data)](assets/security-orchestrator-vulnerabilities.png)

All problems from all devices are in one table, the worst on top. You can search by name, CVE, device or address, and filter by how sure the finding is, how likely it is to be exploited and how it was found. The quick filters are what you will use the most: known to be exploited, public exploit exists, a fix is available.

Each finding is marked as confirmed, probable or possible, and has a status from open to verified fixed. You can also accept a risk, with a reason and an end date, or mark a false alarm. When a later scan no longer sees the problem, it is closed.

A click opens the details: which versions are affected, which one fixes it, why it was flagged and the evidence. For things like Telnet, an open database or UPnP there is also "What to do", with steps for the kind of device it is on, whether a router, a receiver, an appliance, Windows or Linux.

![CVE detail for CVE-2021-41773: description, scores, exploits and Metasploit modules, affected devices and references (lab copy, invented data)](assets/security-orchestrator-cve-detail.png)

Every CVE has its own page too, with a description, scores, which of your devices have it, public exploits, affected versions and fixes for Debian and Ubuntu.

## Scans

![A running scan with its progress and how many devices, services and new findings it has so far (lab copy, invented data)](assets/security-orchestrator-scan-progress.png)

One button checks the whole network. It finds the devices and what runs on them and compares it all with the known vulnerabilities, and you can watch it live.

It scans only the networks you allowed.

If you do not need everything, the advanced form runs a single step, for example only finding devices or only a web check. The history keeps every scan, who started it and how long it took, and can run it again.

## Websites

![Findings of one website with their severity and how to fix each of them (lab copy, invented data)](assets/security-orchestrator-website-findings.png)

Your websites can be checked as well, and for each problem it says how to fix it.

The result can be exported as a report in English or Slovak.

## Remediation

<img src="assets/security-orchestrator-fixes.png" width="566" alt="Packages that can be fixed, with the present and the fixed version and how serious each one is (lab copy, invented data)">

Finding a hole is only half of the work. When the vendor has a fix, the app prepares a plan with the package, the version you have and the version you need, so you do not have to go from machine to machine and look it up.

Nothing is changed behind your back, and when it is done, the app looks again whether the problem is really gone.

It works on Debian and Ubuntu type systems.

## Intel feeds and CVE browser

![Intel feeds: every offline feed with status, last update and record count (lab copy, invented data)](assets/security-orchestrator-intel.png)

New vulnerabilities come out every day, so the app keeps its own fresh copy of the public databases. There are CISA KEV, EPSS, NVD, CVE.org, Exploit-DB, the Metasploit index, Ubuntu, Debian and Red Hat security data, OSV for nine package ecosystems, the CPE dictionary and the list of MAC vendors. You see how fresh each one is and can update it by hand.

Your network is regularly compared with the new data without scanning it again. So if something comes out today, you learn that you have it. And because the data from the distributions is used, a package that was already patched by Debian or Ubuntu is not reported only for its old version number.

![CVE browser, CVEs present on the network, with tabs for known exploited and latest CVEs (lab copy, invented data)](assets/security-orchestrator-cves.png)

In the CVE browser you can look through what is known to be exploited, what is the latest and what is really on your network. You can search by CVE, vendor or product and keep only what ransomware uses.

## Reports, alerts and settings

![Reports: frozen snapshots with SHA-256 and download formats (lab copy, invented data)](assets/security-orchestrator-reports.png)

A report is a snapshot of the whole network, a part of it or one device. It can be downloaded as HTML, JSON, CSV or SARIF.

![Telegram alerts: which events send a message and the lowest score (lab copy, invented data)](assets/security-orchestrator-alerts.png)

You do not have to keep the page open. A Telegram bot writes to you after a scan or an update when there is something serious: a new critical, high or exploited problem on your devices, a new entry in KEV, or a new CVE above the score you choose.

In Settings you say which networks may be scanned and what the app is allowed to use.

What was done, and when, stays written in the log.

---

Private code: [security-orchestrator](https://github.com/logicencoder/security-orchestrator)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
