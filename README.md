# Incident Response with Security Onion

**Four intrusions investigated from alert to indicators, mapped to MITRE ATT&CK.**

![Security Onion](https://img.shields.io/badge/Security%20Onion-investigation-222222)
![Wireshark](https://img.shields.io/badge/Wireshark-packet%20analysis-1679A7?logo=wireshark&logoColor=white)
![ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-C8102E)

All four cases use public training captures and lab sample data. No real organisation's data is involved.

| # | Case | Delivery | Outcome |
|---|---|---|---|
| 1 | [Formbook infostealer](cases/01-formbook.md) | Fake invoice email | Credential theft and exfiltration |
| 2 | [TeamViewer backdoor](cases/02-teamviewer-backdoor.md) | Fake voucher document | Persistent remote access |
| 3 | [RIG exploit kit](cases/03-rig-exploit-kit.md) | Compromised website | Drive-by Flash exploit |
| 4 | [Multi-malware host](cases/04-multi-malware-host.md) | Unknown | Remcos, Dridex and Quasar on one machine |

## Method

```mermaid
flowchart LR
    A[IDS alert<br/>Sguil] --> B[Narrow the window<br/>Kibana]
    B --> C[Read the packets<br/>Wireshark, NetworkMiner]
    C --> D[Extract and hash files]
    D --> E[Confirm independently<br/>VirusTotal, Talos, sandbox]
    E --> F[IOCs, ATT&CK mapping,<br/>recommendations]
```

Each case states which independent sources back its conclusion, and what the evidence could **not** establish.

## Indicators of compromise

[`indicators.csv`](indicators.csv) holds hashes, domains and addresses for all four cases. Network indicators are defanged.

## What the four cases show

- Two of the intrusions needed no software exploit, only a believable email and a disguised file.
- One needed no user decision at all, just a visit to a compromised page.
- One host carried several unrelated malware families. A single alert can be the visible edge of a larger compromise.

Malware samples, emails and packet captures are deliberately not included.
