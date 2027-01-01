# Case 03: RDP Brute Force Investigation

## Alert Overview

| Field | Details |
|---|---|
| Platform | LetsDefend SOC Simulation |
| Event ID | 234 |
| Alert | SOC176 - RDP Brute Force Detected |
| Severity | Medium |
| Event time | 7 March 2024, 11:44 (+03:00) |
| Lab completed | 17 June 2026 |
| Protocol | RDP |
| Firewall action | Allowed |
| Source IP | 218.92.0[.]56 |
| Destination | Matthew (172.16.17.148) |
| Verdict | True Positive |

## Investigation Findings

The alert identified failed RDP authentication attempts originating from one source IP and targeting multiple nonexistent accounts. This pattern is consistent with a brute-force attempt.

The firewall allowed the traffic, but this does not establish that authentication succeeded. The LetsDefend closed alert records a True Positive verdict. Successful access and endpoint compromise remain unverified.

## Investigation Workflow

```mermaid
flowchart TD
 A[RDP brute-force alert] --> B[Review source and destination]
 B --> C[Review failed authentication pattern]
 C --> D[Check firewall action]
 D --> E[Verify Windows authentication and RDP logs]
 E --> F{Suspicious successful login?}
 F -->|Yes| G[Escalate for compromise investigation]
 F -->|No| H[Document attempted brute force]
 F -->|Insufficient evidence| I[Collect additional logs]
```

## Windows Authentication Reference

| Event ID / Concept | Purpose |
|---|---|
| 4625 | Failed logon |
| 4624 | Successful logon |
| Logon Type 10 | Remote interactive logon via RDP |
| TCP 3389 | Default RDP port |

These are recommended log correlation checks, not independently verified raw logs from this case.

## MITRE ATT&CK Mapping

| Technique | Assessment |
|---|---|
| T1110 - Brute Force | Supported by alert metadata |
| T1078 - Valid Accounts | Successful account use not verified |
| T1078.002 - Domain Accounts | Not verified |
| T1059 / T1059.003 - Command and Scripting Interpreter / Windows Command Shell | Not verified |
| T1087 - Account Discovery | Not verified |

The additional techniques are platform-provided mappings, not confirmed findings.

## Recommended Response

1. Correlate failed and successful authentication events using time, IP address and account.
2. Review firewall and RDP session logs to determine whether access succeeded.
3. Escalate suspicious successful sessions to SOC L2 and follow approved containment procedures.
4. Recommend restricted RDP access, MFA where supported, and appropriate account lockout policies.
5. Document findings, evidence and investigation limitations.

## Lessons Learned

- Firewall Allowed does not mean authentication succeeded.
- A True Positive brute-force alert does not automatically prove compromise.
- Correlating authentication, firewall and endpoint logs helps determine impact.

## References

- [MITRE ATT&CK - Brute Force](https://attack.mitre.org/techniques/T1110/)
- [Microsoft - Event 4625](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)
- [Microsoft - Event 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Microsoft - RDP troubleshooting](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/troubleshoot/rdp-error-general-troubleshooting)
