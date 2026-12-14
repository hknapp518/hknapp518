<div align="center">

# Harrison Knapp
### Cybersecurity | Detection Engineering | Azure Cloud Security

**Microsoft Sentinel · Defender XDR · KQL · Threat Hunting · DFIR**

![AZ-500](https://img.shields.io/badge/AZ--500-Azure_Security-0078D4?style=for-the-badge)
![SC-200](https://img.shields.io/badge/SC--200-Security_Operations-5C2D91?style=for-the-badge)
![CySA+](https://img.shields.io/badge/CySA%2B-Security_Analytics-334155?style=for-the-badge)
![Security+](https://img.shields.io/badge/Security%2B-Cybersecurity-334155?style=for-the-badge)

</div>

---

## About Me

I'm a cybersecurity professional specializing in Microsoft Sentinel, Defender XDR, Microsoft Purview, and Azure Security. My projects are inspired by real-world security challenges I've encountered through work, research, and industry discussions. I recreate these scenarios, engineer solutions, and document the technical process and results.

## Featured Security Engineering Projects

### 01 · [Azure Ransomware Honeypot — DFIR & Detection Engineering](https://github.com/hknapp518/Azure-SQL-Honeypot-DFIR-)

![DFIR](https://img.shields.io/badge/DFIR-Incident_Response-334155?style=flat-square) ![Sentinel](https://img.shields.io/badge/Sentinel-KQL-5C2D91?style=flat-square)

Investigated a real-world ransomware/extortion attack against an intentionally exposed Azure Windows/MySQL lab containing synthetic data. Reconstructed the incident, contained the host, recovered data and translated observed behavior into Sentinel analytics.

| Destructive SQL operations observed | Synthetic records restored | New incident-derived detections | Total enabled analytics |
| :---: | :---: | :---: | :---: |
| **34** | **5,298** | **3** | **5** |

**Engineering focus:** Custom telemetry ingestion, KQL analytics, detection tuning, Defender for Endpoint containment and hardened-control validation.

### 02 · [Sentinel Threat Detection Pipeline — ThreatFox](https://github.com/hknapp518/sentinel-threat-detection-pipeline)

![Status](https://img.shields.io/badge/Status-In_Progress-D97706?style=flat-square) ![Python](https://img.shields.io/badge/Python-Automation-3776AB?style=flat-square) ![KQL](https://img.shields.io/badge/KQL-Detection_Engineering-5C2D91?style=flat-square)

Building a threat intelligence pipeline that correlates ThreatFox indicators with network telemetry in Microsoft Sentinel.

```text
ThreatFox API → Python normalization → Azure Monitor / DCR
                                            ↓
                                 Log Analytics tables
                                            ↓
Simulated network telemetry ───────→ KQL correlation
                                            ↓
                              Sentinel incident validation*
```

- Implemented API ingestion, IOC normalization and Azure Monitor upload scripts.
- Developed IP and port correlation logic using controlled, simulated network events.
- Next: live-table correlation, confidence filtering, positive/negative detection tests and scheduled analytics validation.

*Incident validation is planned. Repository currently private while development is underway.*

### 03 · [Azure Healthcare Security Landing Zone](https://github.com/hknapp518/Azure-Healthcare-Security-Landing-Zone)

![Azure](https://img.shields.io/badge/Azure-Cloud_Security-0078D4?style=flat-square) ![Zero Trust](https://img.shields.io/badge/Zero_Trust-Governance-334155?style=flat-square)

Designed and tested a secure Azure foundation for a modeled healthcare workload. Validated Azure Policy enforcement, RBAC separation, hub-spoke networking, NSGs, Private Link, customer-managed encryption and centralized logging. Documented control failures, remediation and production-readiness gaps.

### 04 · [Microsoft Entra ID Security & Identity Detection Lab](https://github.com/hknapp518/Azure-Sentinel-SIEM-SOAR-Lab)

![Entra](https://img.shields.io/badge/Entra_ID-Identity_Security-0078D4?style=flat-square) ![Status](https://img.shields.io/badge/Status-Partial_Implementation-D97706?style=flat-square)

Documented Conditional Access, MFA, legacy authentication blocking, security groups and authentication telemetry, with an initial Sentinel failed-login analytics rule. Further identity detection validation and automated response remain planned.

### 05 · [Microsoft Purview Data Security & Governance](https://github.com/hknapp518/Microsoft-Purview-Governance-Lab)

![Purview](https://img.shields.io/badge/Purview-DLP-0078D4?style=flat-square) ![Splunk](https://img.shields.io/badge/Splunk-SIEM-334155?style=flat-square)

Tested sensitive information classification, custom classifiers and DLP enforcement using fictional healthcare and critical-infrastructure scenarios. Validated security telemetry through Defender XDR, Azure Event Hubs and Splunk.

---

## Threat Hunting Case Studies

[Explore threat hunting write-ups](threat-hunts/README.md) — investigation hypotheses, KQL queries, evidence and findings. First case study in preparation.

## Technical Toolkit

| Domain | Technologies |
| --- | --- |
| Detection & threat hunting | Microsoft Sentinel, KQL, Defender XDR, MITRE ATT&CK |
| Cloud & identity security | Azure Policy, Entra ID, RBAC, Conditional Access, Key Vault, Private Link |
| Automation & telemetry | Python, PowerShell, Logic Apps, Azure Monitor, DCR, Log Analytics |
| Endpoint & data security | Defender for Endpoint, Intune, Purview, DLP |
| Vulnerability management & SIEM | Tenable, Splunk, SPL |

## Additional Engineering Projects

| Project | Focus |
| --- | --- |
| [Enterprise AI Security Platform](https://github.com/hknapp518/Enterprise-AI-Security-Platform) | AI data protection architecture, identity and policy-driven access |
| [Intune Endpoint Lifecycle](https://github.com/hknapp518/intune-endpoint-lifecycle) | PowerShell automation, BitLocker compliance and application deployment |
| [Tenable Vulnerability Management](https://github.com/hknapp518/Tenable-Vulnerability-Management) | Vulnerability scanning, remediation and verification |

---

<div align="center">

**Build controls. Validate detections. Investigate with evidence.**

</div>
