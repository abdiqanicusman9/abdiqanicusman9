# Hi, I'm Abdikani 👋

**Aspiring SOC Analyst** focused on blue team work: detection engineering, alert triage, phishing analysis and Windows forensics.

I build tools that do what analysts do every day: turn raw logs and emails into evidence, detections and incident timelines.

## 🔎 Projects

| Project | What it does | Built with |
|---|---|---|
| [**ez-triage**](https://github.com/abdiqanicusman9/ez-triage) · [live demo](https://abdiqanicusman9.github.io/ez-triage/) | DFIR triage: turns Eric Zimmerman tool output into an ATT&CK-mapped incident report. 85 unit-tested detections, validated on 269 real attack recordings (69% detected, 0 medium+ false positives on a real workstation) | Python, Sigma-style YAML, EZ Tools |
| [**cloud-identity-threat-detection**](https://github.com/abdiqanicusman9/cloud-identity-threat-detection) · [live demo](https://abdiqanicusman9.github.io/cloud-identity-threat-detection/) | Learns how each person and service account behaves across AWS and Azure, then links token theft, impossible travel, privilege escalation and data access into scored incidents. 19 detections, 83% of 700 simulated attacks caught on months not used for tuning | Python, CloudTrail, Entra ID, MITRE ATT&CK |
| [**cloud-detection-lab**](https://github.com/abdiqanicusman9/cloud-detection-lab) · [live demo](https://abdiqanicusman9.github.io/cloud-detection-lab/) | Mini SIEM: 24 Sigma-style detection rules mapped to MITRE ATT&CK across Windows, Linux and AWS CloudTrail logs, with an HTML case-log dashboard | Python, Sigma, MITRE ATT&CK |
| [**phishing-email-analyzer**](https://github.com/abdiqanicusman9/phishing-email-analyzer) | CLI that analyzes `.eml` files for phishing: spoofed headers, SPF/DKIM/DMARC results, deceptive links and risky attachments | Python |
| [**ai-soc-analyst**](https://github.com/abdiqanicusman9/ai-soc-analyst) · [live demo](https://abdiqanicusman9.github.io/ai-soc-analyst/) | Correlates SIEM alerts into incidents and triages them with an LLM, with prompt-injection guardrails | Python, Claude API |

## 🛠️ Skills & tools

- **Detection & SIEM:** Sigma rules, MITRE ATT&CK mapping, Windows Security/System event logs (4624, 4625, 4672, 7045)
- **Email security:** header analysis, SPF / DKIM / DMARC, link and attachment triage
- **Windows forensics:** Eric Zimmerman's tools (EvtxECmd, PECmd, LECmd, Timeline Explorer), Prefetch, LNK files
- **Network:** Wireshark, PCAP analysis
- **Automation:** Python, PowerShell, Git, GitHub Actions (CI on every project)

## 📫 Contact

Open to **SOC Analyst / Blue Team** roles and internships.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdikani-osman-abdalla-abdalla-98b250342)
