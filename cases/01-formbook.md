# Case 1: Formbook infostealer

**Date:** 14 December 2017 · **Vector:** phishing attachment · **Impact:** data theft

## Timeline (UTC)

| Time | Event |
|---|---|
| 18:14 | Fake invoice email sent |
| 19:39 | Delivered to the mail server |
| 19:39 to 23:03 | Attachment opened (exact time not captured) |
| 23:03 | First command-and-control check-in |
| 23:17 | Last beacon inside the capture |

## What happened

The email claimed a balance had already been paid against an attached invoice. The attachment was a zip holding a single file ending in `.pdf.rar.exe`: an executable posing as a document. No macro or exploit was needed.

Once run, it installed Formbook and began sending HTTP GET and POST requests to `/ob/` across a rotating set of decoy and live domains.

## Confirmation

- IDS signature `ET TROJAN Formbook 0.3 Checkin`
- VirusTotal: 61 of 70 engines
- Cisco Talos: named Formbook detection
- Hybrid Analysis: threat score 100/100

## MITRE ATT&CK

| Tactic | Technique |
|---|---|
| Initial Access | T1566.001 Spearphishing Attachment |
| Execution | T1204.002 Malicious File |
| Defense Evasion | T1036.007 Double File Extension, T1027 Obfuscation |
| Credential Access | T1555.003 Credentials from Web Browsers |
| Collection | T1056.001 Keylogging, T1115 Clipboard Data |
| Command and Control | T1071.001 Web Protocols, T1008 Fallback Channels |
| Exfiltration | T1041 Over C2 Channel |

## Not established

What data left the host, whether the malware survived a reboot, and which domain was the real server.

## Response

1. Isolate and reimage the host.
2. Reset every credential used or saved on it.
3. Block the listed domains.
4. Reject stacked-extension attachments at the mail gateway.
