# Case 04: SQL Injection Investigation

## Alert Overview

| Field | Details |
|---|---|
| Platform | LetsDefend SOC Simulation |
| Event ID | 235 |
| Alert | SOC127 - SQL Injection Detected |
| Severity | High |
| Difficulty | Medium |
| Event time | 7 March 2024, 12:51 (+03:00) |
| Lab completed | 29 May 2026 |
| Verdict | True Positive |
| Playbook result | 67% |

## Evidence Reviewed

| Indicator | Observed value |
|---|---|
| Source IP | 118.194.247[.]28 |
| Destination IP | 172.16.20.12 |
| Destination hostname | WebServer1000 |
| HTTP method | GET |
| HTTP status | 200 |
| Device action | Allowed |
| Request characteristics | URL-encoded injection indicators |
| Authorized testing | No evidence found in lab feedback |

## Investigation Findings

The case feedback describes reconnaissance activity followed by SQL injection attempts against the web server. The recorded HTTP request contained suspicious database-query manipulation patterns and embedded script content. The raw payload is omitted from this public report.

I initially categorized the alert as XSS and assumed the traffic was part of a planned test. The playbook feedback corrected both decisions: the primary attack was SQL injection, and no planned test was identified.

The platform classified the alert as a True Positive. Although the request received HTTP 200, successful database access, command execution and data theft were not independently verified.

## Investigation Workflow

```mermaid
flowchart TD
 A[Web attack alert] --> B[Review HTTP request metadata]
 B --> C[Identify injection indicators]
 C --> D[Correlate source IP with prior alerts]
 D --> E[Check authorized testing records]
 E --> F[Review application and database logs]
 F --> G[Assess impact and escalate]
 G --> H[Document findings and remediation]
```

## SQL Injection vs XSS

| SQL Injection | Cross-Site Scripting |
|---|---|
| Targets database queries | Targets browser-side script execution |
| May expose or modify stored data | May compromise user sessions or page integrity |
| Prevent with parameterized queries | Prevent with context-aware output encoding |

## MITRE ATT&CK Mapping

| Technique | Evidence assessment |
|---|---|
| T1595 - Active Scanning | Prior scanning reported in lab feedback |
| T1190 - Exploit Public-Facing Application | Consistent with injection attempts |
| T1133 - External Remote Services | Platform mapping; not independently verified |
| T1552.001 - Credentials in Files | Platform mapping; credential access not verified |

## Recommended Response

1. Preserve web server, WAF and database logs.
2. Correlate related requests and suspicious server activity.
3. Escalate the High-severity alert for further investigation.
4. Recommend parameterized database queries, input validation and least-privilege database access.
5. Apply approved traffic restrictions and remediation as appropriate.

## Lessons Learned

- URL-encoded requests can contain multiple attack indicators.
- Classify attacks based on the primary behavior, not a single keyword.
- Verify authorized testing before treating malicious-looking traffic as legitimate.
- HTTP 200 does not establish successful exploitation.

## Evidence Limitations

This report is based on LetsDefend alert details and completed playbook feedback. Raw server logs and post-exploitation impact were not independently revalidated for this report.

## References

- [OWASP Top 10 2025 - A05 Injection](https://top10.owasp.org/2025/A05_2025-Injection/)
- [OWASP - SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [MITRE ATT&CK - T1595](https://attack.mitre.org/techniques/T1595/)
- [MITRE ATT&CK - T1190](https://attack.mitre.org/techniques/T1190/)
