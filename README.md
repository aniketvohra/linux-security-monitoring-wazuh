# Linux Security Monitoring, Vulnerability Assessment & Compliance Auditing with Wazuh SIEM

A hands-on SOC lab built on AWS to practice real-world Linux security monitoring — threat detection, File Integrity Monitoring, vulnerability management, and compliance auditing — using Wazuh.

<p>
  <img src="https://img.shields.io/badge/Wazuh-0166B3?style=flat-square" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white" />
</p>

---

## Overview

This repo documents a personal Wazuh SIEM lab deployed on AWS, built to practice the day-to-day work of a SOC analyst end to end — not just alert detection, but vulnerability management and compliance auditing too. Every screenshot below is from a real, live deployment: a Wazuh Manager and a monitored Ubuntu agent, both running as EC2 instances, generating and catching real events.

The lab covers four pillars:
- **Threat detection** — privilege escalation attempts, password changes, SSH brute force
- **File Integrity Monitoring (FIM)** — unauthorized file and permission changes
- **Vulnerability Detection** — CVE scanning against installed packages
- **Security Configuration Assessment (SCA)** — CIS benchmark compliance scoring

## Lab Architecture

```
                    AWS (ap-south-1 / Mumbai)
        ┌───────────────────────────────────────────┐
        │                                             │
        │   EC2: wazuh-manager (t3.medium)            │
        │   ├── Wazuh Manager + Dashboard             │
        │   ├── Rule engine (decoders + rules)        │
        │   ├── Vulnerability Detection module         │
        │   └── OpenSearch (alert storage & search)   │
        │              ▲                               │
        │              │ agent events/alerts           │
        │              │                               │
        │   EC2: wazuh-agent-01 (t3.micro)             │
        │   └── Ubuntu 24.04.4 LTS                     │
        │       Agent monitors:                        │
        │         • auth.log / journald (SSH, su, PAM) │
        │         • syscheck (File Integrity Monitoring)│
        │         • installed packages (CVE scanning)   │
        │         • CIS benchmark configuration checks  │
        └───────────────────────────────────────────┘
```

## Screenshots

### 1. Architecture — EC2 Instances

| | |
|---|---|
| ![Architecture EC2 Instances 1](screenshots/01-Architecture-EC2-Instances-1.png) | ![Architecture EC2 Instances 2](screenshots/01-Architecture-EC2-Instances-2.png) |

`wazuh-manager` (t3.medium) and `wazuh-agent-01` (t3.micro), both running in AWS ap-south-1 (Mumbai).

### 2. Agent Enrollment

![Agent Enrollment](screenshots/02-Agent-Enrollment.png)

The Ubuntu 24.04.4 LTS agent successfully enrolled and reporting as active to the Wazuh Manager.

---

### 3. Detections

#### Failed Privilege Escalation (`su`)

**What happened:** A `su` attempt to switch to another account (`attacker1`) failed due to an incorrect password — captured by the `su` decoder, which logged "User missed the password to change UID."

**How to trigger it:**
```bash
su attacker1
# (enter an incorrect password)
```

**MITRE ATT&CK:** T1548 — Abuse Elevation Control Mechanism *(closest fit — MITRE doesn't have a dedicated `su` sub-technique; T1548.003 covers `sudo` specifically)*

![Failed Privilege Escalation](screenshots/03-Failed-Privilege-Escalation.png)

---

#### Password Change Detection

**What happened:** A password change for the account `hacker` was captured via PAM (`pam_unix(passwd:chauthtok)`), confirming Wazuh tracks credential changes on monitored accounts — important for spotting account takeover or unauthorized changes to sensitive accounts.

**How to trigger it:**
```bash
sudo passwd hacker
```

**MITRE ATT&CK:** T1098 — Account Manipulation

![Password Change Detection](screenshots/04-Password-Change-Detection.png)

---

#### File Integrity Monitoring — Custom File (`/etc/evil.conf`)

**What happened:** Modification to a custom, non-standard file was detected and flagged (`syscheck.event: modified`, `syscheck.changed_attributes: mtime`), demonstrating that FIM isn't limited to default OS files — custom paths can be monitored too.

**How to trigger it:**
```bash
sudo nano /etc/evil.conf
# make any change and save
```

**MITRE ATT&CK:** T1565 — Data Manipulation

![FIM EvilConf](screenshots/05-FIM-EvilConf.png)

---

#### File Integrity Monitoring — `/etc/passwd` Permission Change

**What happened:** A permission change on `/etc/passwd` was detected (`syscheck.changed_attributes: permission`), showing FIM catches metadata changes, not just content changes — critical since `/etc/passwd` defines every account on the system.

**How to trigger it:**
```bash
sudo chmod 777 /etc/passwd
# (or any permission change on a FIM-monitored file)
```

**MITRE ATT&CK:** T1222 — File and Directory Permissions Modification

![FIM Passwd](screenshots/06-FIM-Passwd.png)

---

#### SSH Failed Login (Brute Force Indicator)

**What happened:** Multiple SSH authentication failures from the same external source IP against the `ubuntu` account were captured by the `sshd` decoder ("User missed the password more than one time") — the classic signature of a brute-force attempt.

**How to trigger it:**
```bash
# From an attacking host, attempt several failed SSH logins in quick succession
for i in {1..6}; do ssh invaliduser@<target-ip>; done
```

**MITRE ATT&CK:** T1110 / T1110.001 — Brute Force: Password Guessing

![SSH Failed Login](screenshots/11-SSH-Failed-Login.png)

---

### 4. Vulnerability Assessment

Wazuh's Vulnerability Detection module scanned installed packages on the agent and correlated them against known CVEs:

- **59 Critical**, **524 High**, **730 Medium**, **33 Low** severity findings, with 343 pending evaluation
- Top affected package: `linux-aws` (kernel), on Ubuntu 24.04.4 LTS
- Findings span multiple publication years, with a clear concentration of Critical/High severity issues in recent kernel CVEs

| | |
|---|---|
| ![Vulnerability Assessment 1](screenshots/07-Vulnerability-Assessment-1.png) | ![Vulnerability Assessment 2](screenshots/07-Vulnerability-Assessment-2.png) |

#### CVE Details

Drilling into the Critical-severity findings surfaces specific CVEs (e.g., `CVE-2026-46244`, `CVE-2026-46185`) tied to the `linux-aws` kernel package — each linked out to its full CVE record for remediation planning.

![CVE Details](screenshots/08-CVE-Details.png)

### 5. Security Configuration Assessment (SCA)

Ran a **CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0** scan against the agent:

- **127 checks passed**, **135 failed**, **17 not applicable** — a compliance score of **48%**
- 279 total checks evaluated, covering kernel module restrictions, filesystem hardening, and more

This demonstrates the same kind of compliance-gap analysis used to map infrastructure against frameworks like PCI-DSS or CIS benchmarks in a production SOC.

![SCA Assessment](screenshots/09-SCA-Assessment.png)

### 6. Agent Log Ingestion

A general view of the log pipeline in action — confirming the agent is actively shipping a broad range of event types (PAM session events, syscheck/FIM events, and more) into Wazuh, not just the specific detections highlighted above.

![Agent Log Ingestion](screenshots/10-Agent-Log-Ingestion.png)


> **Note:** MITRE ATT&CK mappings above are best-fit based on the observed technique, and Wazuh rule IDs/levels aren't stated explicitly since they weren't fully visible in the captured Document Details panel — check the `rule.id` field in your own dashboard if you want to cite exact rule numbers.

## How to Use This Repo

If you're learning SOC fundamentals, use this as a companion lab guide: pick a detection above, run the trigger command on your own Wazuh-monitored host, and confirm you see a similar event fire in Discover. It's a practical way to build intuition for how Linux auth/audit events, file integrity checks, and vulnerability data map to SIEM detections and MITRE ATT&CK techniques — the same mental model used in real alert triage.

## Future Additions

- CloudTrail integration (extending this lab into AWS-native log monitoring)
- Custom Wazuh active-response scripts (auto-block, auto-disable-account)
- Custom detection rules beyond the default ruleset
- Remediating and re-scanning the SCA findings to track compliance score improvement over time

## Setup

This lab uses a standard Wazuh Manager + Agent deployment on AWS EC2 (Wazuh Manager on one instance, Wazuh Agent on the monitored Ubuntu instance, communicating over the default Wazuh ports). For installation, follow the official Wazuh documentation:

👉 [Wazuh Installation Guide](https://documentation.wazuh.com/current/installation-guide/index.html)
