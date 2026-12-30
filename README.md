# Abdikani Osman

I'm working towards a SOC analyst role. Most of what I know about detection and forensics I've
learned by building small tools and then testing where they fail, and those tools are what you'll find here.

## Projects

### Network

**[company-network-lab](https://github.com/abdiqanicusman9/company-network-lab)**<br>
A small company network on my laptop. An OPNsense firewall keeps servers and staff apart, and 17 tests with the firewall log
as proof show that it does. Active Directory is the next part.

**[bgp-hijack-watch](https://github.com/abdiqanicusman9/bgp-hijack-watch)** ([watch the replays](https://abdiqanicusman9.github.io/bgp-hijack-watch/))<br>
Finds networks that announce internet addresses belonging to someone else, live or in old records. I tested it on 17 real
cases, from YouTube in 2008 to crypto thefts in 2022. The first version caught two of seven it hadn't seen, the final one four of five.

**[fake-site-spotter](https://github.com/abdiqanicusman9/fake-site-spotter)** ([real or fake? try it](https://abdiqanicusman9.github.io/fake-site-spotter/))<br>
Reads the public logs of new website certificates and picks out names that imitate a known company, with the reason for
every alarm. It caught 91 of 103 confirmed fakes of the brands it watches. In six recorded hours, 21 of the 22 confirmed
alarms came before the site was on Poland's official warning list, some by days.

**[scan-rewind](https://github.com/abdiqanicusman9/scan-rewind)** ([watch a replay](https://abdiqanicusman9.github.io/scan-rewind/))<br>
Reads a Wireshark recording of a port scan and works out what the scanner knows now: open ports, service versions, even the
Nmap command. I checked it against Nmap's own reports of random scans. The first round missed 11 of 79, the last two none of 120.

**[hospital-apt-forecast](https://github.com/abdiqanicusman9/hospital-apt-forecast)** ([replay an attack](https://abdiqanicusman9.github.io/hospital-apt-forecast/))<br>
An attacker hides in a hospital network for weeks. This reads the logs and predicts where they will be a week from now. In 30
simulated hospitals it had never seen, it warned before the data theft in 22 of 22 cases, without a false alarm. It also works
out the best reaction, and shows which common rules wrongly accuse the night shift.

### Windows

**[ez-triage](https://github.com/abdiqanicusman9/ez-triage)** ([sample report](https://abdiqanicusman9.github.io/ez-triage/))<br>
Eric Zimmerman's tools give you thousands of rows of CSV. This reads them and tells you what looks wrong, in what
order it happened and what to check next. I ran it against 269 recordings of real attacks and it picked up 186.

**[keylog-detector](https://github.com/abdiqanicusman9/keylog-detector)** ([sample report](https://abdiqanicusman9.github.io/keylog-detector/))<br>
Finds programs on Windows that can quietly read the keyboard. It reads each program's import table and the
places things start by themselves, then flags the ones that can capture keys, turn them into letters and send
them out, with a reason for each. Pure Python, no dependencies; honest that a well-hidden one can still slip past.

### Malware and code review

**[static-analysis-casebook](https://github.com/abdiqanicusman9/static-analysis-casebook)**<br>
Two cases, from the first look to the fix. A packed Windows trojan: what it can do, and YARA and Sigma rules to find it. And a
PHP login that let anybody in as admin: I attacked it in 11 ways, 10 worked, and after the repair none does.

### Cloud

**[nhi-threat-detection](https://github.com/abdiqanicusman9/nhi-threat-detection)** ([sample report](https://abdiqanicusman9.github.io/nhi-threat-detection/))<br>
Finds the accounts that don't belong to people: keys, pipelines, apps and AI agents. Scores how dangerous each one is and
explains why, including the ones that can quietly become admin. Python, FastAPI and PostgreSQL, tested on simulated logs.

**[cloud-identity-threat-detection](https://github.com/abdiqanicusman9/cloud-identity-threat-detection)** ([sample report](https://abdiqanicusman9.github.io/cloud-identity-threat-detection/))<br>
Learns how each person and service account normally behaves in AWS and Azure, then flags stolen sessions, impossible
travel and people giving themselves admin. Tested on simulated logs, including the attacks it misses.

**[cloud-detection-lab](https://github.com/abdiqanicusman9/cloud-detection-lab)** ([sample report](https://abdiqanicusman9.github.io/cloud-detection-lab/))<br>
A small SIEM with 24 rules for Windows, Linux and AWS logs, and one attack that crosses all three.

### Email and alert triage

**[phishing-email-analyzer](https://github.com/abdiqanicusman9/phishing-email-analyzer)**<br>
Give it a saved email and it checks the sender, SPF/DKIM/DMARC, links and attachments, then scores it out of 100.

**[ai-soc-analyst](https://github.com/abdiqanicusman9/ai-soc-analyst)** ([sample queue](https://abdiqanicusman9.github.io/ai-soc-analyst/))<br>
Groups SIEM alerts into incidents and has a language model write the first triage. The interesting part was stopping
attackers from talking to the model through the logs.

## What I work with

- Detection: Sigma-style rules, MITRE ATT&CK, Windows event logs, CloudTrail, Entra ID logs
- Forensics: EvtxECmd, PECmd, LECmd, Timeline Explorer
- Email and network: header analysis, SPF/DKIM/DMARC, Wireshark
- Code: Python, PowerShell, Git, GitHub Actions

## Contact

I'm open to SOC analyst and blue team jobs or internships. The best way to reach me is
[LinkedIn](https://www.linkedin.com/in/abdikani-osman-abdalla-abdalla-98b250342).
