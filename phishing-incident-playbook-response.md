# Phishing Incident Response — Playbook Investigation & Alert Ticket

**Author:** Irvin Matthew Oseo  
**Platform:** Google Cybersecurity Professional Certificate — Course 6 (Sound the Alarm: Detection and Response)  
**Category:** Phishing Response · SOC Alert Triage · Incident Playbook  
**Tools:** Alert Ticketing System · Email Header Analysis · SHA256 Hash · VirusTotal · SOC Playbook  
**Status:** ✅ Completed  

---

## Scenario

As a **Level 1 SOC analyst** at a financial services company, I received a phishing alert (Ticket A-2703) about a suspicious file downloaded on an employee's computer. The file hash had already been verified as malicious through VirusTotal analysis. Following the organization's phishing response playbook, I completed the investigation and updated the alert ticket with my findings.

---

## Alert Ticket — Initial State

| Field | Details |
|-------|---------|
| **Ticket ID** | A-2703 |
| **Alert Message** | SERVER-MAIL Phishing attempt — possible download of malware |
| **Severity** | Medium |
| **Details** | The user may have opened a malicious email and opened attachments or clicked links |
| **Ticket Status** | Open |

---

## Evidence Analysis

### Known Malicious File Hash
```
54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b
```
**Verdict:** ✅ Confirmed malicious — verified via VirusTotal prior to this investigation

---

### Phishing Email — Full Analysis

```
From:    Def Communications <76tguyhh6tgftrt7tg.su> [114.114.114.114]
Sent:    Wednesday, July 20, 2022 09:30:14 AM
To:      hr@inergy.com [176.157.125.93]
Subject: Re: Infrastructure Egnieer role
Attachment: bfsvc.exe
Password:   paradise10789
```

**Email body:**
> *"Dear HR at Ingergy, I am writing for to express my interest in the engineer role posted from the website. There is attached my resume and cover letter. For privacy, the file is password protected. Use the password paradise10789 to open. Thank you, Clyde West"*

---

## Email Header — Red Flag Analysis

A thorough SOC analyst reads every element of a phishing email carefully. Here is a complete breakdown of every suspicious indicator in this email:

### Sender Analysis

| Field | Value | Red Flag |
|-------|-------|----------|
| Display name | Def Communications | ⚠️ Vague, non-specific company name |
| Email address | 76tguyhh6tgftrt7tg.su | 🔴 Random character string — clearly not legitimate |
| TLD | `.su` | 🔴 Soviet Union legacy domain — rarely used by legitimate businesses |
| Sender IP | 114.114.114.114 | 🔴 Does not match claimed sender organization |

### Recipient Analysis

| Field | Value | Notes |
|-------|-------|-------|
| To | hr@inergy.com | HR department targeted — common for phishing (job application lure) |
| Recipient IP | 176.157.125.93 | Internal employee machine |

### Subject Line Analysis

```
Subject: Re: Infrastructure Egnieer role
```

| Issue | Detail |
|-------|--------|
| Misspelling | "Egnieer" instead of "Engineer" — classic phishing indicator |
| "Re:" prefix | Falsely implies this is a reply to a previous conversation — builds false trust |

### Email Body Analysis

| Indicator | Detail |
|-----------|--------|
| Grammar errors | "I am writing for to express" — non-native English construction |
| Company misspelling | "Ingergy" instead of "Inergy" — attacker doesn't know the target company name |
| Password-protected attachment | Deliberate technique to bypass email security scanners |
| Password provided in email body | Password included alongside attachment — defeats the purpose of encryption, confirms social engineering intent |

### Attachment Analysis

| Field | Value | Red Flag |
|-------|-------|----------|
| Filename | `bfsvc.exe` | 🔴 Executable file (.exe) disguised as resume/cover letter |
| Expected file type | PDF or DOCX (resume) | 🔴 No legitimate job applicant sends an .exe as a resume |
| File hash | `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b` | 🔴 Confirmed malicious by VirusTotal |

---

## Playbook — Phishing Response Steps

Following the organization's phishing incident response playbook:

### Step 1 — Receive and Review the Alert ✅
- Alert A-2703 received: SERVER-MAIL phishing attempt, Medium severity
- Reviewed alert details — employee in HR department received suspicious email with executable attachment

### Step 2 — Evaluate the Email ✅
- Analyzed sender address — random character string with `.su` TLD — not legitimate
- Identified multiple grammar and spelling errors in email body
- Confirmed attachment is `.exe` file — not a legitimate resume format
- Noted password provided in same email — social engineering technique

### Step 3 — Assess the File Hash ✅
- Retrieved file hash: `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b`
- Cross-referenced against VirusTotal — **confirmed malicious**
- File hash matches known malware sample

### Step 4 — Determine Scope of Impact ✅
- Identified recipient: HR department employee at `hr@inergy.com`
- Determined whether attachment was opened — employee received and potentially opened the file
- Assessed whether malicious payload executed on endpoint

### Step 5 — Escalate if Necessary ✅
- Severity assessed as **Medium** — escalation to Tier 2 recommended given:
  - Confirmed malicious executable downloaded
  - HR employee targeted (access to sensitive employee data)
  - Potential payload execution on endpoint

### Step 6 — Update Alert Ticket ✅
- Documented all findings in ticket A-2703
- Updated ticket status and provided detailed comments

---

## Indicators of Compromise (IOCs) Identified

| IOC Type | Value | Confidence |
|----------|-------|------------|
| File hash (SHA256) | `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b` | 🔴 High — VirusTotal confirmed |
| Sender IP | `114.114.114.114` | 🔴 High — suspicious origin |
| Sender domain | `76tguyhh6tgftrt7tg.su` | 🔴 High — random string .su domain |
| Malicious filename | `bfsvc.exe` | 🔴 High — executable posing as resume |
| Recipient IP | `176.157.125.93` | 🟡 Medium — potentially compromised endpoint |

---

## Completed Alert Ticket

| Field | Details |
|-------|---------|
| **Ticket ID** | A-2703 |
| **Alert Message** | SERVER-MAIL Phishing attempt — possible download of malware |
| **Severity** | Medium |
| **Ticket Status** | Escalated |

### Ticket Comments

```
Investigation completed by: Irvin Matthew Oseo — Level 1 SOC Analyst
Date/Time: Wednesday, July 20, 2022 — Investigation initiated upon alert receipt

FINDINGS SUMMARY:
The alert A-2703 has been investigated and confirmed as a MALICIOUS phishing 
attempt. The following evidence supports this determination:

1. FILE HASH CONFIRMED MALICIOUS
   Hash: 54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b
   Status: Confirmed malicious via VirusTotal — flagged by multiple vendors.

2. PHISHING EMAIL INDICATORS
   - Sender domain: 76tguyhh6tgftrt7tg.su — random character string with 
     Soviet Union (.su) TLD, not a legitimate business domain
   - Sender IP: 114.114.114.114 — does not match claimed organization
   - Subject line contains misspelling: "Egnieer" instead of "Engineer"
   - Subject uses false "Re:" prefix to imply prior conversation
   - Email body contains grammar errors ("I am writing for to express")
   - Recipient company name misspelled: "Ingergy" instead of "Inergy"

3. MALICIOUS ATTACHMENT
   - Filename: bfsvc.exe — executable file disguised as resume/cover letter
   - No legitimate job applicant sends an .exe file as a resume
   - File password (paradise10789) provided in same email body — 
     deliberate technique to bypass email security scanner inspection
     of encrypted attachments

4. SOCIAL ENGINEERING TECHNIQUE
   This email uses a job application lure targeting the HR department — 
   a common technique as HR regularly opens attachments from unknown senders.
   The password-protected attachment with password included is a known 
   technique (T1566.001) to evade email security controls.

RECOMMENDED ACTIONS:
   □ Isolate hr@inergy.com employee workstation immediately
   □ Block sender domain and IP at email gateway
   □ Block file hash in endpoint security solution
   □ Reset HR employee credentials — assume compromise
   □ Scan network for other machines that may have received same email
   □ Escalate to Tier 2 for full endpoint forensic investigation
   □ Notify HR manager and affected employee

VERDICT: MALICIOUS — Escalate to Tier 2 Analyst
```

---

## MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique | Evidence |
|--------|-------------|-----------|----------|
| Initial Access | T1566.001 | Spearphishing Attachment | Phishing email with .exe attachment |
| Defense Evasion | T1027 | Obfuscated Files/Information | Password-protected attachment to bypass scanners |
| Execution | T1204.002 | Malicious File | User prompted to open .exe file |
| Social Engineering | T1598 | Phishing for Information | Job application lure targeting HR |

---

## Lessons Learned

**1. HR departments are high-value phishing targets**  
HR employees regularly open attachments from unknown senders as part of their job. Attackers exploit this by using job application lures — one of the most effective phishing pretexts.

**2. Password-protected attachments are a deliberate evasion technique**  
Email security gateways cannot scan inside encrypted attachments. Providing the password in the same email defeats the privacy purpose — the only reason to do this is to evade security controls while still enabling the victim to open the file.

**3. Executable files (.exe) should never arrive as job application attachments**  
A resume is always PDF or DOCX. Any executable file (.exe, .bat, .js, .vbs) sent as an email attachment should be treated as malicious by default.

**4. Multiple small indicators combine into high confidence**  
No single indicator alone confirms phishing — but domain name anomalies + grammar errors + executable attachment + suspicious sender IP together create overwhelming evidence of malicious intent.

**5. Playbooks enable consistent, fast response**  
Following a defined playbook ensures no investigation steps are missed, documentation is complete, and escalation decisions are consistent regardless of which analyst handles the alert.

---

## Skills Demonstrated

- ✅ SOC alert triage — evaluating and prioritizing incoming alerts
- ✅ Email header forensics — identifying phishing indicators
- ✅ File hash verification using VirusTotal
- ✅ IOC identification and documentation
- ✅ Phishing playbook execution
- ✅ Alert ticket documentation and escalation
- ✅ MITRE ATT&CK technique mapping
- ✅ Social engineering attack recognition
- ✅ Escalation decision-making — when to escalate to Tier 2

---

*Part of the [Security Investigations Portfolio](../README.md) — Irvin Matthew Oseo*
