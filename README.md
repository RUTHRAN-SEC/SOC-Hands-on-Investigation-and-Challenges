<div align="center">

# SOC Hands-On Investigations & DFIR Portfolio

**Evidence-driven SOC investigations, documented the way a real analyst would hand them off.**

![Focus](https://img.shields.io/badge/Focus-SOC%20%7C%20DFIR-1f6feb?style=flat-square)
![Level](https://img.shields.io/badge/Level-SOC%20Analyst%20L1%2FL2-2da44e?style=flat-square)
![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-d1242f?style=flat-square)
![Platforms](https://img.shields.io/badge/Platforms-TryHackMe%20%7C%20BTLO-8250df?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

[Investigation Areas](#investigation-areas) · [Case Index](#case-index) · [Methodology](#investigation-methodology) · [Report Format](#standard-report-format) · [Toolkit](#toolkit) · [Skills](#skills-demonstrated)

</div>

---

## Overview

This repository is a portfolio of hands-on SOC and DFIR investigations completed in lab environments and CTF-style challenges on **TryHackMe**, **Blue Team Labs Online (BTLO)**, **Cyber Defender** and **HackTheBox**.

Every case is written as a short incident report rather than a walkthrough. It states what was observed, how it was validated, what the attacker did, and what the defender should do next.

Each investigation aims to:

- Identify and validate malicious activity
- Extract and enrich indicators of compromise (IOCs)
- Reconstruct attacker behaviour and timeline
- Map findings to **MITRE ATT&CK**
- Reach a clear verdict with actionable recommendations

> **Lab work only.** All cases come from lab or CTF environments. No real organisations, customers or personal data are involved. See [Disclaimer & Spoiler Policy](#disclaimer--spoiler-policy).

---

## Investigation Areas

| Area | Focus | Typical Evidence |
|---|---|---|
| [**Phishing Analysis**](Phishing%20Analysis/) | Email header forensics, URL and attachment triage, phishing chain reconstruction | `.eml` files, headers, URLs, attachments |
| [**Malware Analysis**](Malware%20Analysis/) | Static and behavioural analysis, sandbox detonation, IOC extraction | Samples, sandbox reports, hashes |
| [**Endpoint Analysis**](Endpoint%20Analysis/) | Windows and Linux log investigation, endpoint detection, attacker activity on hosts | Event logs, auth logs, process telemetry |
| [**Network Traffic Analysis**](Network%20Traffic%20Analysis/) | Packet-level investigation, C2 and exfiltration detection | PCAP files |
| [**CVE Report Analysis**](CVE%20report%20Analysis/) | Vulnerability impact, exploitation path, detection and mitigation | Advisories, PoC behaviour |
| [**Threat Intelligence Reports**](Threat%20intelligence%20Report/) | Actor and campaign profiling from open-source intelligence | OSINT, reputation data |

---

## Case Index

Each folder holds its own write-ups. Every case lists its platform, key finding and mapped ATT&CK techniques in its report header.

| Category | Platforms | Browse |
|---|---|---|
| Phishing | TryHackMe, BTLO | [Phishing Analysis](Phishing%20Analysis/) |
| Malware | TryHackMe, BTLO | [Malware Analysis](Malware%20Analysis/) |
| Endpoint / Logs | TryHackMe, BTLO | [Endpoint Analysis](Endpoint%20Analysis/) |
| Network | TryHackMe, BTLO | [Network Traffic Analysis](Network%20Traffic%20Analysis/) |
| Vulnerability | Public advisories | [CVE Report Analysis](CVE%20report%20Analysis/) |
| Threat Intel | OSINT | [Threat Intelligence Reports](Threat%20intelligence%20Report/) |

<!--
When you want one row per case, replace the table above with:

| # | Case | Platform | Category | Key Finding | MITRE ATT&CK | Write-up |
|---|---|---|---|---|---|---|
| 1 | Case name | TryHackMe | Phishing | One-sentence finding | T1566.001 | [Read](Phishing%20Analysis/case-name.md) |
-->

---

## Investigation Methodology

Every case follows the same analyst workflow:

```mermaid
flowchart LR
    A[Alert / Evidence] --> B[Triage]
    B --> C[Scope & Collect]
    C --> D[Analyse & Enrich IOCs]
    D --> E[Map to ATT&CK]
    E --> F[Verdict]
    F --> G[Recommendations]
```

1. **Triage**: understand the alert, assess severity, decide whether it is worth deeper analysis.
2. **Scope & collect**: gather logs, packets, files and headers relevant to the incident.
3. **Analyse & enrich**: extract IOCs and enrich them using threat intelligence sources.
4. **Map to ATT&CK**: tie observed behaviour to tactics and techniques.
5. **Verdict**: true positive, false positive or benign, with a confidence level.
6. **Recommend**: containment, eradication and detection improvements.

---

## Standard Report Format

All write-ups share one structure, so cases are easy to compare and read quickly.

| Section | Purpose |
|---|---|
| **Summary** | What happened, in 2-3 sentences |
| **Timeline** | Key events in chronological order |
| **IOCs** | IPs, domains, URLs, hashes and filenames (defanged) |
| **ATT&CK Mapping** | Tactic, technique ID and supporting evidence |
| **Verdict** | Classification and confidence |
| **Recommendations** | Containment, remediation and detection ideas |

---

## Toolkit

<table>
<tr>
<td width="50%" valign="top">

**SIEM & Log Analysis**
Splunk · Elastic Stack · Windows & Linux Event Logs

**Network & Traffic Analysis**
Wireshark · Tcpdump

**Email & Phishing Analysis**
PhishTool · Message Header Analyzer

</td>
<td width="50%" valign="top">

**Malware & Sandbox Analysis**
Any.Run · Joe Sandbox · Hybrid Analysis · MalwareBazaar · Malshare

**Threat Intelligence & OSINT**
VirusTotal · urlscan.io · AbuseIPDB · GreyNoise · IPinfo.io · MITRE ATT&CK

**Utilities**
CyberChef

</td>
</tr>
</table>

---

## Skills Demonstrated

| Skill | Where it shows up |
|---|---|
| SIEM alert triage | [Endpoint Analysis](Endpoint%20Analysis/) |
| IOC extraction & enrichment | [Phishing](Phishing%20Analysis/), [Malware](Malware%20Analysis/), [Threat Intel](Threat%20intelligence%20Report/) |
| Phishing email investigation | [Phishing Analysis](Phishing%20Analysis/) |
| Malware behaviour analysis | [Malware Analysis](Malware%20Analysis/) |
| Log correlation (Windows & Linux) | [Endpoint Analysis](Endpoint%20Analysis/) |
| Network traffic analysis | [Network Traffic Analysis](Network%20Traffic%20Analysis/) |
| Vulnerability analysis | [CVE Report Analysis](CVE%20report%20Analysis/) |
| MITRE ATT&CK mapping | Every case |
| Incident documentation | Every case, via the standard report format |

---

## Repository Structure

```text
.
├── Phishing Analysis/
├── Malware Analysis/
├── Endpoint Analysis/
├── Network Traffic Analysis/
├── CVE report Analysis/
├── Threat intelligence Report/
└── README.md
```

---

## Disclaimer & Spoiler Policy

- **Lab and CTF work only.** No real data, organisations or individuals are involved.
- **Spoilers.** Write-ups emphasise methodology and reasoning over answers. Flags, passwords and room answers are redacted, and active rooms are not published in full. Please respect each platform's rules on sharing solutions.
- **Defensive intent.** Techniques are documented for detection and response learning only.

---

## About the Author

**RUTHRAN-SEC**: Cyber Security Enthusiast | SOC Analyst | DFIR | Cloud & AI Security | Blue Team  

Continuously building practical detection and investigation skills. This repository is updated as new labs and challenges are completed.

[GitHub Profile](https://github.com/RUTHRAN-SEC)
