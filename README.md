# detection-rules

Curated, **vendor-neutral detection content** for SOC monitoring and threat hunting,
authored from hands-on triage and incident-response work and mapped to
[MITRE ATT&CK](https://attack.mitre.org/). Rules are written in the open
[Sigma](https://github.com/SigmaHQ/sigma) format (portable across SIEMs) with
ready-to-run [KQL](https://learn.microsoft.com/azure/data-explorer/kusto/query/)
equivalents for Microsoft Sentinel / Defender XDR.

> All content here is **general and based on publicly known techniques**. Nothing
> in this repo is derived from, or specific to, any employer's environment or data.

## Why
Detections age. Maintaining them as code — versioned, peer-reviewable, ATT&CK-tagged —
makes coverage measurable and gaps visible. This repo is a small, growing reference
of detections I find broadly useful, with notes on intent, false positives, and tuning.

## Layout
```
rules/   Sigma rules (.yml) — portable detection logic
kql/     KQL queries for Microsoft Sentinel / Defender XDR
```

## Coverage
| Detection | ATT&CK | Sigma | KQL |
|---|---|---|---|
| Encoded / obfuscated PowerShell execution | [T1059.001](https://attack.mitre.org/techniques/T1059/001/), [T1027](https://attack.mitre.org/techniques/T1027/) | [✓](rules/win_encoded_powershell.yml) | [✓](kql/encoded_powershell.kql) |
| Web shell written to a web-accessible path | [T1505.003](https://attack.mitre.org/techniques/T1505/003/) | [✓](rules/web_shell_dropped.yml) | — |

## Using these
- **Sigma →** convert to your backend with [sigma-cli](https://github.com/SigmaHQ/sigma-cli):
  `sigma convert -t <backend> rules/win_encoded_powershell.yml`
- **KQL →** paste into a Sentinel Analytics rule or a Defender Advanced Hunting query.

Every rule lists its **intent**, **known false positives**, and **tuning notes** —
treat them as a starting point and baseline against your own environment before alerting.

## Contributing / roadmap
Adding detections incrementally — identity (Entra) anomalies, suspicious OAuth grants,
LOLBins, and cloud control-plane abuse are next. Issues and PRs welcome.

## License
[MIT](LICENSE) — use freely, attribution appreciated.
