# SOC Investigation Labs

Hands-on SOC investigation portfolio by **Shaik Abdul Rehman**, CompTIA Security+ certified BCA graduate.

This repository documents my practical training in alert triage, log correlation, threat intelligence, incident analysis and evidence-based reporting. All investigations take place in authorized training environments.

| Case | Alert | Severity | Verdict |
|---|---|---|---|
| [01 — Phishing Email Investigation](01-Phishing-Email-Investigation/README.md) | SOC282 | Medium | True Positive |
| [02 — Malware Investigation](02-Malware-Investigation/README.md) | SOC153 | Medium | True Positive |
| [03 — RDP Brute Force Investigation](03-RDP-Brute-Force-Investigation/README.md) | SOC176 | Medium | True Positive |
| [04 — SQL Injection Investigation](04-Web-Attack-Investigation/README.md) | SOC127 | High | True Positive |
| [05 — Privilege Escalation Investigation](05-Privilege-Escalation-Investigation/README.md) | SOC335 | Medium | True Positive |
| [06 — Ransomware Investigation](06-Ransomware-Investigation/README.md) | Challenge | N/A | Completed (100%) |
| [07 — Data Leakage Investigation](07-Data-Leakage-Investigation/README.md) | SOC202 | High | True Positive |


## Phishing Analysis — SOC L1 Workflow

```mermaid
flowchart TD
    A[Phishing Alert] --> B[Review subject, sender and recipient]
    B --> C[Inspect headers and email authentication]
    C --> D[Identify suspicious links or attachments]
    D --> E[Validate indicators with approved threat intelligence]
    E --> F[Correlate email, DNS, proxy and endpoint logs]
    F --> G{Evidence supports malicious activity?}
    G -->|Yes| H[True Positive]
    G -->|No| I[False Positive if benign evidence is sufficient]
    G -->|Uncertain| J[Escalate for further investigation]
    H --> K[Recommend quarantine, containment and escalation]
    I --> L[Document reason and close alert]
    K --> M[Document evidence and incident timeline]
    J --> M
    classDef start fill:#164e63,color:#fff,stroke:#0891b2
    classDef bad fill:#7f1d1d,color:#fff,stroke:#ef4444
    classDef good fill:#14532d,color:#fff,stroke:#22c55e
    class A,B,C,D,E,F start
    class H,K bad
    class I,L good
```

## Email Authentication — SPF, DKIM and DMARC

```mermaid
flowchart LR
    A[Incoming Email] --> B[SPF: authorized sending server?]
    A --> C[DKIM: valid digital signature?]
    B --> D[DMARC: authenticated domain aligns with visible From?]
    C --> D
    D --> E{SPF or DKIM passes and aligns?}
    E -->|Yes| F[DMARC pass]
    E -->|No| G[DMARC fail: apply domain policy]
    F --> H[Continue content and reputation checks]
    G --> H
```

| Check | Purpose |
|---|---|
| SPF | Verify whether the sending IP is authorized for the envelope sender domain. |
| DKIM | Verify a domain's cryptographic signature and message integrity. |
| DMARC | Check alignment with the visible From domain and advise handling/reporting. |
| From / Reply-To / Return-Path | Compare identities and look for unexpected discrepancies. |
| Received headers | Review the message route and originating server evidence. |
| Authentication-Results | Inspect SPF, DKIM and DMARC results from a trusted mail gateway. |
| URLs and attachments | Inspect indicators safely; use approved reputation checks or sandboxing. |

> Authentication passing does not guarantee that a message is safe. A legitimate or attacker-controlled domain can also send phishing emails.

## Essential Email and Network Protocols

| Protocol | Common ports | Purpose |
|---|---|---|
| SMTP | 25, 587, 465 | Send and relay email |
| IMAP | 143, 993 | Access and synchronize mail |
| POP3 | 110, 995 | Retrieve email |
| DNS | 53 TCP/UDP | Resolve domains and retrieve MX and authentication records |
| HTTPS | 443 | Encrypted web traffic; investigate links without visiting them directly |
| TLS | Depends on service | Encrypt data in transit |

## MITRE ATT&CK — Phishing Techniques

```mermaid
flowchart TD
    A[Initial Access: T1566 Phishing] --> B[T1566.001 Spearphishing Attachment]
    A --> C[T1566.002 Spearphishing Link]
    B --> D[Possible T1204.002 Malicious File Execution]
    C --> E[Possible T1204.001 Malicious Link Execution]
    D --> F[Correlate endpoint process and network evidence]
    E --> F
    F --> G[Confirm observed behavior before mapping more techniques]
```

| Technique | SOC evidence to check |
|---|---|
| T1566 — Phishing | Mail gateway logs, suspicious sender, subject and content |
| T1566.001 — Attachment | Attachment name, hash, approved sandbox findings |
| T1566.002 — Link | Extracted URL, threat intelligence and proxy/DNS events |
| T1204.001 — Malicious Link | Evidence of a user opening a malicious link |
| T1204.002 — Malicious File | Endpoint process and file execution evidence |
| T1059 — Command and Scripting Interpreter | Script or command interpreter activity, only when observed |

## Analyst Decision Checklist

- Was the email delivered, blocked or quarantined?
- Are the sender, header and domain consistent?
- Are the URL or attachment indicators malicious?
- Did the recipient click or execute anything?
- What endpoint, network or identity evidence supports the verdict?
- What containment or escalation is appropriate?

**Remember:** delivery is not proof of compromise. Map only what the evidence supports.

## References
- [MITRE ATT&CK — Phishing](https://attack.mitre.org/techniques/T1566/)
- [Microsoft Learn — DMARC](https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/use-dmarc-to-validate-email)
- [Microsoft Learn — SPF](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-spf-configure)

*The diagrams are study references. Individual case reports distinguish verified observations from recommended response actions.*
