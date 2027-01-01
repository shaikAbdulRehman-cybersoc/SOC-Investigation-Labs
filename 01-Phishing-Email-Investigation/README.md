# SOC Case Study 01 — Deceptive Email Investigation

## Incident Overview
- Platform: LetsDefend (simulated SOC)
- Alert: SOC282 — Deceptive Mail Detected
- Event ID: 257
- Severity: Medium
- Mail subject: Free Coffee Voucher
- Investigation completed: 29 May 2026
- Final verdict: True Positive

## Investigation Findings
I reviewed a suspicious email alert involving a promotional coffee voucher. The sender domain used unusual spelling, which warranted further investigation. The alert's device action was Allowed, indicating that the message reached the recipient.

The platform recorded the final classification as a True Positive. The closed case confirms delivery but does not independently establish whether the victim clicked the link or executed a file.

## Evidence Reviewed
- Exchange alert metadata
- Sender domain and email subject
- Email delivery status
- Closed-alert investigation verdict

## MITRE ATT&CK
- T1566 — Phishing
- T1566.002 — Spearphishing Link (platform mapping)

## Recommended Response
- Quarantine the suspicious email.
- Check mail and endpoint logs for user interaction.
- Escalate if evidence of execution or compromise is found.
- Record the investigation and supporting evidence.

## Lessons Learned
I learned that an Allowed device action means the email was delivered. Delivery alone does not prove that the endpoint was compromised. I must correlate additional evidence before declaring compromise.

## Limitations
This case study is based on my closed-alert review. Full email headers, URL reputation results and endpoint telemetry were not available during the documentation review. Recommended response actions are not claimed as completed.

## Screenshot Evidence
![SOC282 closed alert and verdict](alert-evidence.png)
