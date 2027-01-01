# Case 06 — Ransomware Investigation

## Overview

| Field | Details |
|---|---|
| Platform | LetsDefend |
| Challenge | Ransomware Attack |
| Investigation Type | Memory Forensics |
| Malware Family | Sodinokibi (REvil) |
| Completion | 100% |
| Badge | Ransomware Expert |
| Completed | 23 April 2026 |

## Investigation Objective

Identify evidence of ransomware activity from a memory dump of a compromised Windows machine and document relevant forensic artifacts.

## Investigation Findings

- Identified a suspicious DLL in the user's temporary directory.
- Identified the DLL's MD5 hash and a ransom note artifact.
- Identified the initial payload's download source in the lab environment.
- Identified a copy of the legitimate application msmpeng.exe in the temporary directory.
- Identified the ransomware family as Sodinokibi, also known as REvil.

## SOC L1 Investigation Workflow

```mermaid
flowchart TD
    A[Ransomware Activity] --> B[Collect Memory Evidence]
    B --> C[Identify Suspicious Files and Processes]
    C --> D[Extract File Hashes and Network Indicators]
    D --> E[Identify Ransomware Family]
    E --> F[Assess Impact and Escalate]
    F --> G[Recommend Containment and Recovery]
```

## MITRE ATT&CK Mapping

| Tactic | Technique | Relevance |
|---|---|---|
| Impact | T1486 — Data Encrypted for Impact | Known behavior of REvil ransomware |

The mapping describes the ransomware family's known behavior. The extent of file encryption was not independently established in this report.

## Recommended Detection and Response

- Monitor abnormal file modifications and ransom note creation.
- Investigate suspicious processes and DLLs in temporary folders.
- Isolate affected endpoints when authorized.
- Preserve memory and endpoint evidence.
- Escalate to the incident response team.
- Validate clean backups before recovery.

## Lessons Learned

Memory forensics can help identify malicious artifacts, suspicious processes, file hashes and ransomware families. A legitimate executable name alone is not proof of safe activity.

## Achievement

Successfully completed the Ransomware Attack challenge with 100% progress and earned the Ransomware Expert badge.

## References

- [MITRE ATT&CK — REvil](https://attack.mitre.org/software/S0496/)
- [MITRE ATT&CK — T1486](https://attack.mitre.org/techniques/T1486/)

> This case study documents an authorized training challenge, not a production incident. Containment and recovery are recommended actions.
