# Case 01: [Alert rule name]

**Verdict:** True Positive / False Positive | **Severity:** Low / Medium / High | **Escalated:** Yes / No

**Source:** TryHackMe SOC Simulator, Introduction to Phishing (simulated)

## Summary
One or two sentences: what happened and what I decided.

## Alert details
- Date/time:
- Alert rule:
- Recipient:
- Sender:
- Subject:
- Firewall action (allowed / blocked):

## Investigation
1. Sender and message: what looked right or wrong (SPF / DKIM / DMARC if shown)
2. URL or IP check: TryDetectThis result
3. SIEM search: what I searched and what I found
4. Attachment: name and hash, if there was one
5. Did the user click? (log evidence)

## IOCs (defanged)
| Type | Value |
|---|---|
| Sender | example@badsite[.]com |
| URL | hxxps://badsite[.]com/login |
| IP | 203.0.113[.]45 |

## Containment
What I would do: block the sender, purge the email, reset the password, isolate the host.

## MITRE ATT&CK
T1566 – Phishing

## What I learned
One or two honest lines.
