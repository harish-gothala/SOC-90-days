"# SOC-90-days" 
# SOC-90: Hands-On Tier-1 SOC Analyst Learning Path

A structured, proof-of-work security operations repository focused on mastering the core **80/20 Tier-1 SOC Analyst skills** through daily hands-on labs, alert triage, detection engineering, and documented investigations.

Instead of passive course-watching, every topic follows a strict **lab-first, proof-before-progress** workflow: build the environment, generate or investigate real telemetry, document the reasoning, and commit daily.

---

## Target Capabilities

By the end of this learning path, this repository will demonstrate verified hands-on execution across:

- **Network & Packet Analysis:** Explaining end-to-end web traffic (`DNS`, `ARP`, `TCP`, `TLS`, `HTTP`, `NAT`) and investigating malicious PCAPs in Wireshark.
- **Host & Log Forensics:** Analyzing Linux (`auth.log`, `journalctl`) and Windows Event Logs (`4624`, `4625`, `4688`, `4720`, `7045`, `1102`, `4698`, `4104`) alongside **Sysmon** telemetry (`IDs 1, 3, 11, 22`).
- **Phishing & Alert Triage:** Inspecting email headers (`SPF`, `DKIM`, `DMARC`, `Received` chains), safely enriching IOCs (VirusTotal, URLhaus), and documenting **30 closed alerts** with clear verdicts and remediation steps.
- **SIEM Investigation & Detection:** Writing investigative queries and ATT&CK-mapped detection rules in both **Splunk (SPL)** and **Microsoft Sentinel (KQL)**.
- **Adversary Emulation & Endpoint Detection:** Running controlled **Atomic Red Team** techniques against a Windows endpoint, validating alerts in **Wazuh** and **Splunk**, and writing custom rules to close detection gaps.
- **Incident Response:** Producing structured incident reports, timelines, ATT&CK Navigator layers, and IR playbooks aligned with **NIST SP 800-61 Rev. 3** and **CISA** guidance.

---

## Learning Roadmap (Progressive 11-Week Schedule)

- **Start Date:** December 4, 2026
- **Pace:** Progressive ramp — starting at **2 hours/day** (1 hr learn / 1 hr hands-on lab & commit), scaling to **3–4 hours/day** during SIEM, detection engineering, and capstone phases.

| Phase | Focus Area | Key Tools & Artifacts | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1: Foundations** | Networking, Wireshark, Linux CLI, Windows Event Logs, Sysmon, Security+ Core, MITRE ATT&CK | Ubuntu LTS, Kali, Windows 11 Eval, Wireshark, Sysmon, ATT&CK Navigator | In Progress |
| **Phase 2: Triage** | Phishing Email Forensics, PCAP Malware Analysis, Structured Ticketing | MXToolbox, VirusTotal, URLhaus, BTLO, Malware-Traffic-Analysis, LetsDefend (Alerts 1–10) | Planned |
| **Phase 3: SIEM** | Log Ingestion, SPL Querying, Detection Rules, Cloud SIEM Basics | Splunk Enterprise, Universal Forwarder, BOTS v3, Microsoft Sentinel (KQL), Alerts 11–20 | Planned |
| **Phase 4: Endpoint & IR** | Open-Source SIEM/XDR, Attack Simulation, Custom Rules, Threat Intel, IR Playbooks | Wazuh, Atomic Red Team, abuse.ch, NIST SP 800-61 Rev. 3, CyberDefenders, Alerts 21–30 | Planned |
| **Phase 5: Capstone** | End-to-End Attack-to-Detection Pipeline, Incident Report & Alert Replay | Windows 11 + Sysmon + Splunk + Atomic Red Team, Architecture Diagram, Full Report | Planned |

---

## Home Lab Architecture

All labs run inside an isolated **Host-Only** virtual network on a local hypervisor (one SIEM server active at a time):

- **Attacker / Triage VM:** Kali Linux (controlled SSH/network testing & isolated PCAP analysis)
- **Linux Endpoint / SIEM Server:** Ubuntu LTS (SSH log analysis, Splunk Enterprise, Wazuh Server)
- **Windows Endpoint:** Windows 11 Enterprise Evaluation + Sysmon (SwiftOnSecurity config) + Universal Forwarder / Wazuh Agent

---

## Operating Standards

- **Daily Commits:** Every study day ends with a documented commit (lab note, command, query, or finding).
- **Write First, Read Second:** Unguided challenges (MTA, Blue Team Labs, CyberDefenders) are investigated and written up independently before checking official solutions, followed by a "What I Missed" review.
- **ATT&CK Mapping:** Every attack simulation and detection write-up is tagged with its MITRE ATT&CK technique ID (e.g., `T1110`, `T1543.003`).
- **20-Minute Stuck Rule:** Troubleshooting blocks are logged in `stuck-log.md` with hypotheses tested before consulting hints.
- **Operational Safety & Sanitization:** Only self-owned lab VMs are tested. No passwords, API keys, live malware binaries, private logs, or third-party answer keys are published in this repository.

---

## Repository Structure

```text
soc-90/
├── README.md          # Learning path overview & progress tracker
├── alerts.md          # 30-alert SOC triage log (source, verdict, evidence, ATT&CK, action)
├── stuck-log.md       # Troubleshooting journal (20-minute rule)
├── daily-log/         # Daily progress logs & Boss Day summaries
├── notes/             # Topic notes, cheat sheets & Event ID references
├── writeups/          # Phishing tickets, PCAP investigations, BOTS & lab reports
├── playbooks/         # Incident response playbooks & detection rules (SPL / KQL / Wazuh XML)
└── capstone/          # Final attack-to-detection lab, timeline & architecture diagram
