# Case 07 — Data Leakage and Malicious Browser Extension

## Incident Overview

| Field | Details |
|---|---|
| Platform | LetsDefend SOC Simulation |
| Alert | SOC202 — FakeGPT Malicious Chrome Extension |
| Event ID | 153 |
| Severity | High |
| Category | Data Leakage |
| Difficulty | Medium |
| Event Date | 29 May 2023 |
| Case Closed | 17 June 2026 |
| Verdict | True Positive |

## Investigation Objective

Assess suspicious browser extension activity, identify indicators of compromise, and evaluate the potential exposure of sensitive information.

## Investigation Findings

- The alert identified a suspicious Chrome extension on the endpoint Samuel.
- Chrome was associated with a locally downloaded CRX extension package.
- The device action was Allowed, indicating the activity was not blocked by that control.
- The platform classified the alert as a True Positive.
- Actual credential theft, session hijacking or data exfiltration was not independently confirmed.

## Indicators of Compromise

| Indicator | Value |
|---|---|
| Hostname | Samuel |
| Internal IP | 172.16.17.173 |
| Process | chrome.exe |
| Extension file | hacfaophiklaeolhnmckojjjjbnappen.crx |
| SHA-256 | 7421f9abe5e618a0d517861f4709df53292a5f137053a227bfb4eb8e152a4669 |
| Device Action | Allowed |

## SOC L1 Investigation Workflow

```mermaid
flowchart TD
    A[Suspicious Browser Extension Alert] --> B[Review Endpoint and Process Evidence]
    B --> C[Identify Extension and File Hash]
    C --> D[Assess Extension Permissions]
    D --> E[Review DNS and Network Logs]
    E --> F[Assess Potential Data Exposure]
    F --> G[Escalate and Recommend Containment]
```

## MITRE ATT&CK Mapping

| Technique | Description | Assessment |
|---|---|---|
| T1176.001 | Browser Extensions | Relevant to observed extension activity |
| T1189 | Drive-by Compromise | Platform mapping; initial access method not confirmed |
| T1204 | User Execution | Platform mapping; user interaction not confirmed |

## Potential Security Impact

Malicious extensions with excessive permissions may expose browser sessions, credentials and sensitive information. The actual impact depends on their permissions and observed behavior.

## Recommended Incident Response

- Escalate the high-severity alert to Tier 2.
- Preserve browser and endpoint evidence.
- Review extension permissions and network connections.
- Remove unauthorized extensions under approved procedures.
- Investigate suspicious sign-ins and revoke affected sessions if necessary.
- Enforce an approved browser extension policy.
- Review DLP and proxy logs for possible unauthorized transfers.

## Lessons Learned

A trusted browser can still host an untrusted extension. An Allowed device action does not establish whether data was stolen. A SOC analyst must correlate endpoint, identity and network evidence before confirming exfiltration.

## References

- [MITRE ATT&CK — Browser Extensions](https://attack.mitre.org/techniques/T1176/001/)
- [MITRE ATT&CK — Drive-by Compromise](https://attack.mitre.org/techniques/T1189/)
- [MITRE ATT&CK — User Execution](https://attack.mitre.org/techniques/T1204/)

> This case study documents an authorized SOC training simulation. Response actions are recommendations, not completed production activities.
