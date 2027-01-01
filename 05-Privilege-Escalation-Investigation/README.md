# Case 05 — Windows Privilege Escalation Investigation

## Incident Overview

| Field | Details |
|---|---|
| Platform | LetsDefend SOC Simulation |
| Alert | SOC335 — CVE-2024-49138 Exploitation Detected |
| Event ID | 313 |
| Severity | Medium |
| Category | Privilege Escalation |
| Host | Victor |
| Event Date | 22 January 2025 |
| Case Closed | 29 May 2026 |
| Verdict | True Positive |
| Playbook Accuracy | 80% |

## Investigation Objective

Identify suspicious process execution, assess malware reputation, verify the endpoint protection status, and evaluate potential privilege escalation.

## Investigation Findings

- The alert identified suspicious activity associated with `svohost.exe`.
- PowerShell was listed as the parent process.
- The lab feedback reported that 30 of 72 security vendors flagged the file as malicious.
- Endpoint evidence in the feedback indicated that the malware executed and was not quarantined.
- Network logs, according to the feedback, indicated a connection to a remote archive download.
- The simulation classified the incident as a True Positive.

## Indicators of Compromise

| Indicator | Value |
|---|---|
| Compromised host under investigation | Victor |
| Internal IP | 172.16.17.207 |
| Suspicious process | svohost.exe |
| Process ID | 7640 |
| File path | C:\temp\service_installer\svohost.exe |
| SHA-256 | b432dcf4a0f0b601b1d79848467137a5e25cab5a0b7b1224be9d3b6540122db9 |
| Device action | Allowed |

## SOC L1 Investigation Workflow

```mermaid
flowchart TD
    A[Privilege Escalation Alert] --> B[Review Process and Parent Process]
    B --> C[Check File Hash Reputation]
    C --> D[Verify EDR Action]
    D --> E[Correlate Network Logs]
    E --> F[Assess Privilege and Impact]
    F --> G[Escalate to Tier 2]
    G --> H[Recommend Containment and Patching]
```

## MITRE ATT&CK Mapping

| Technique | Description | Assessment |
|---|---|---|
| T1068 | Exploitation for Privilege Escalation | Relevant to the CVE alert; elevated privileges not independently confirmed |
| T1059.001 | PowerShell | Relevant parent process observed |
| T1055 | Process Injection | Platform mapping; not independently verified |
| T1548 | Abuse Elevation Control Mechanism | Platform mapping; not independently verified |
| T1110 | Brute Force | Platform mapping; not independently verified |

## Recommended Incident Response

- Escalate the incident for further investigation.
- Isolate the affected endpoint if authorized.
- Preserve process and network evidence.
- Hunt for the suspicious hash across other endpoints.
- Verify Windows security updates for CVE-2024-49138.
- Investigate whether SYSTEM-level privileges were obtained.

## Lessons Learned

A detected threat is not necessarily a blocked or quarantined threat. I initially selected Quarantined, but the lab feedback showed that the process had executed. This reinforced the importance of verifying endpoint actions against actual execution evidence.

The vulnerability affects the Windows Common Log File System driver. Although the alert was rated Medium, the potential business impact merits further assessment.

## References

- [Microsoft Security Advisory](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2024-49138)
- [NIST Vulnerability Database](https://nvd.nist.gov/vuln/detail/CVE-2024-49138)
- [MITRE ATT&CK T1068](https://attack.mitre.org/techniques/T1068/)

> This investigation was performed in an authorized training environment. Findings are based on the alert and platform feedback. Successful privilege elevation and completed containment were not independently confirmed.
