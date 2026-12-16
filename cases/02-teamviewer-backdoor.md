# Case 2: VBScript downloader and TeamViewer backdoor

**Date:** 14 to 15 December 2017 · **Vector:** phishing attachment · **Impact:** remote access

## Timeline (UTC)

| Time | Event |
|---|---|
| 21:34 | "Black Friday voucher" email sent |
| 21:40 | Delivered to the mail server |
| 00:39 | Payload domain resolved and executable downloaded |
| 00:40 | TeamViewer session established |
| 00:50 | Last TeamViewer traffic inside the capture |

## What happened

The Word document held no macro. It embedded an OLE package shown as an icon, and double-clicking it ran a VBScript that:

1. Downloaded a second-stage executable into `%APPDATA%`.
2. Added persistence twice: an hourly scheduled task and a `Run` registry key.
3. Rewrote the open document into an ordinary-looking coupon to hide what it had done.

The payload installed a genuine TeamViewer client and used it as a backdoor over port 5938, blending in with legitimate support traffic.

## Confirmation

- IDS alerts for the DNS query and TeamViewer keep-alives
- VirusTotal: 28 of 58 engines flag the script
- Cisco Talos: named downloader detection
- Hybrid Analysis: threat score 100/100

## MITRE ATT&CK

| Tactic | Technique |
|---|---|
| Initial Access | T1566.001 Spearphishing Attachment |
| Execution | T1204.002 Malicious File, T1059.005 Visual Basic |
| Persistence | T1053.005 Scheduled Task, T1547.001 Run Keys |
| Defense Evasion | T1027 Obfuscation, T1036 Masquerading |
| Command and Control | T1105 Ingress Tool Transfer, T1219 Remote Access Software |
| Impact | T1565.001 Stored Data Manipulation |

## Response

This one outranks a plain infostealer: the attacker holds live, hands-on access.

1. Isolate the host and end the session.
2. Remove the scheduled task and registry key.
3. Reset credentials and review activity during the access window.
4. Block the payload domain and relay addresses; alert on unapproved remote-access tools.
