# Incident Response with Security Onion

**Four intrusions investigated from the first alert to a confirmed malware family, with indicators, MITRE ATT&CK mapping and response plans.**

![Security Onion](https://img.shields.io/badge/Security%20Onion-222222) ![Sguil](https://img.shields.io/badge/Sguil-8B0000) ![Kibana](https://img.shields.io/badge/Kibana-005571?logo=kibana&logoColor=white) ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?logo=wireshark&logoColor=white) ![NetworkMiner](https://img.shields.io/badge/NetworkMiner-4B5563) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT&CK-C8102E)

All cases use public training captures and the sample data built into Security Onion. No real organisation's data is involved.

## The four cases

| # | Case | Delivery | What happened | Confirmed by |
|---|---|---|---|---|
| 1 | [Formbook infostealer](cases/01-formbook.md) | Fake invoice email | `.pdf.rar.exe` attachment, data beaconed to 14 rotating domains | IDS, VirusTotal (61/70), Talos, sandbox |
| 2 | [TeamViewer backdoor](cases/02-teamviewer-backdoor.md) | Fake voucher document | Embedded script, double persistence, genuine TeamViewer as backdoor | IDS, VirusTotal (28/58), Talos, sandbox |
| 3 | [RIG exploit kit](cases/03-rig-exploit-kit.md) | Compromised website | Hidden redirects to a Flash exploit (CVE-2015-3105) | IDS, VirusTotal (33/60) |
| 4 | [Multi-malware host](cases/04-multi-malware-host.md) | Not captured | Dropper, Remcos RAT, Dridex downloader and Quasar infrastructure | IDS, VirusTotal (53/70), Talos |

## Method

```mermaid
flowchart LR
    A[IDS alert<br/>Sguil] --> B[Narrow the window<br/>Kibana]
    B --> C[Read the packets<br/>Wireshark]
    C --> D[Extract files<br/>NetworkMiner, HTTP export]
    D --> E[Hash and confirm<br/>VirusTotal, Talos, Hybrid Analysis]
    E --> F[Report: timeline, IOCs,<br/>ATT&CK, response]
```

| Tool | Used for |
|---|---|
| Sguil | Alert triage, rule details, pivoting into the session |
| Kibana | Filtering a wide time range, geolocating external addresses |
| Wireshark | Packet detail and exporting transferred files |
| NetworkMiner | Quick view of files moved in a capture |
| VirusTotal, Cisco Talos, Hybrid Analysis | Independent confirmation of each verdict |

Two rules were applied to every case: state which sources back a conclusion, and say plainly what the evidence **could not** show.

## Cross-case comparison

| | Case 1 | Case 2 | Case 3 | Case 4 |
|---|---|---|---|---|
| User action needed | Ran a file | Double-clicked an icon | None, just browsing | Ran files |
| Goal | Steal data | Keep access | Deliver malware | Access and banking theft |
| Persistence seen | No | Task and Run key | No | Not determined |
| Main risk | Bounded data loss | Open-ended control | Every visitor exposed | Stacked compromise |

### ATT&CK coverage

| Tactic | Techniques observed |
|---|---|
| Initial Access | T1566.001 Spearphishing Attachment, T1189 Drive-by Compromise |
| Execution | T1204.002 Malicious File, T1059.005 Visual Basic, T1203 Client Exploitation |
| Persistence | T1053.005 Scheduled Task, T1547.001 Run Keys |
| Defense Evasion | T1027 Obfuscation, T1036 Masquerading, T1036.007 Double Extension, T1497 Sandbox Evasion |
| Credential Access and Collection | T1555.003 Browser Credentials, T1056.001 Keylogging, T1115 Clipboard |
| Command and Control | T1071.001 Web Protocols, T1008 Fallback Channels, T1105 Tool Transfer, T1219 Remote Access Software, T1571 Non-Standard Port, T1573 Encrypted Channel |
| Exfiltration and Impact | T1041 Over C2 Channel, T1565.001 Data Manipulation |

## Consolidated recommendations

**Immediately:** isolate the affected hosts, reset every credential used on them, and block the listed domains and addresses.

**This quarter:**
- Reject stacked-extension attachments (`.pdf.exe`, `.rar.exe`) at the mail gateway.
- Open emailed documents in Protected View and restrict embedded OLE packages.
- Retire Flash and filter known exploit-kit redirect patterns.
- Alert on unapproved remote-access tools, unusual ports and unexpected Dynamic DNS updates.

**Ongoing:** phishing training using these exact lures, an easy way to report suspicious files, and regular hunting for the listed indicators.

No single control stops all four: training and mail filtering cover cases 1 and 2, patching covers case 3, and network anomaly detection is what would catch case 4.

## Indicators of compromise

[`indicators.csv`](indicators.csv) lists file hashes, domains, URLs and addresses by case. Network indicators are **defanged** (`[.]`) so they cannot be clicked by accident.

## Repository layout

```
cases/            One write-up per investigation
indicators.csv    All indicators, ready to import or search
```

Malware samples, emails and packet captures are deliberately not included.
