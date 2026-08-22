# Incident Response Journal — Healthcare Ransomware Attack

**Author:** Irvin Matthew Oseo  
**Platform:** Google Cybersecurity Professional Certificate — Course 6 (Sound the Alarm: Detection and Response)  
**Category:** Incident Response · Ransomware · Phishing  
**Tools:** Incident Handler's Journal · 5 W's Framework · NIST Incident Response Lifecycle  
**Status:** ✅ Completed  

---

## Incident Overview

| Field | Details |
|-------|---------|
| **Date** | July 23, 2024 |
| **Entry** | #1 |
| **Incident Type** | Ransomware Attack |
| **Industry** | Healthcare |
| **Time of Detection** | Tuesday, 9:00 AM |
| **Impact** | Full business operations shutdown — patient records inaccessible |
| **Tools Used** | None (initial documentation phase) |

---

## Scenario

A small U.S. healthcare clinic specializing in primary-care services experienced a ransomware attack on a Tuesday morning at approximately 9:00 AM. Multiple employees reported being unable to access files including critical patient medical records, causing a complete shutdown of business operations.

A ransom note was displayed on affected computers demanding a large sum of money in exchange for a decryption key to restore access to the encrypted files. The attack was attributed to an organized cybercriminal group known to specifically target organizations in the **healthcare and transportation industries**.

---

## The 5 W's — Incident Documentation

### 👤 Who
An organized group of unethical hackers known to target healthcare and transportation sector organizations. The group demonstrates advanced capabilities including:
- Targeted spear-phishing campaigns
- Custom malware delivery via email attachments
- Ransomware deployment with encryption capabilities
- Organized extortion operations

### 📋 What
A **ransomware security incident** involving:
1. Targeted phishing emails sent to multiple employees
2. Malicious email attachment delivering malware upon download
3. Malware installation providing attackers network access
4. Ransomware deployment encrypting critical files across systems
5. Ransom demand displayed via note on affected computers

### 📍 Where
At a small U.S. healthcare clinic providing primary-care services. Systems affected included:
- Employee workstations and computers
- Medical records database and file systems
- Business operations software and tools
- Potentially the entire network given the scope of encryption

### ⏰ When
- **Attack detected:** Tuesday morning, approximately 9:00 AM
- **Impact:** Immediate — employees unable to access files upon arriving at work or starting systems
- **Business disruption:** Full operational shutdown required

### ❓ Why
The incident occurred due to a combination of factors:

**Attack vector:** Targeted phishing emails exploiting human vulnerability — employees downloaded a malicious attachment, bypassing technical controls by using social engineering.

**Attacker motivation:** Financial — the ransom note demanded a large sum of money in exchange for the decryption key. This is consistent with ransomware-as-a-service (RaaS) criminal operations.

**Why healthcare was targeted:** Healthcare organizations are high-value targets because:
- Patient data is time-critical — hospitals cannot operate without records
- Many clinics run legacy systems with unpatched vulnerabilities
- High likelihood of paying ransom due to patient safety implications
- Healthcare data has high resale value on dark web markets

---

## NIST Incident Response Lifecycle — Applied to This Incident

```
Preparation → Detection → Containment → Eradication → Recovery → Post-Incident
```

### Phase 1 — Preparation (Pre-Incident Gaps Identified)
Based on the incident, the organization likely lacked:
- ❌ Email security gateway to filter malicious attachments
- ❌ Security awareness training to detect phishing attempts
- ❌ Endpoint Detection and Response (EDR) to catch malware execution
- ❌ Network segmentation to limit ransomware lateral movement
- ❌ Offline backups to enable recovery without paying ransom

### Phase 2 — Detection & Analysis
- **Detection method:** Employee reports — computers displaying ransom notes and inability to access files
- **Detection time:** Approximately 9:00 AM Tuesday
- **Indicators of Compromise (IOCs):**
  - Ransom note displayed on multiple workstations
  - Files encrypted and inaccessible
  - Multiple employees affected simultaneously
  - Known threat actor group targeting healthcare sector

### Phase 3 — Containment
**Immediate actions taken:**
- Shut down computer systems to prevent further encryption spread
- Contacted external organizations for technical assistance
- Isolated affected systems from the network

**Recommended containment steps (SOC perspective):**
```
1. Disconnect affected systems from network immediately
2. Identify patient zero — which employee opened the phishing email first?
3. Block attacker C2 (Command & Control) IP addresses at firewall
4. Preserve system images for forensic investigation
5. Alert all employees — do not open any attachments
```

### Phase 4 — Eradication
**Recommended eradication steps:**
```
1. Identify and remove all malware from affected systems
2. Patch vulnerabilities exploited during the attack
3. Reset all user credentials — assume all passwords compromised
4. Implement email filtering rules to block similar phishing attempts
5. Scan all systems for persistence mechanisms left by attackers
```

### Phase 5 — Recovery
**Recommended recovery steps:**
```
1. Restore systems from clean offline backups (if available)
2. Verify restored data integrity before reconnecting to network
3. Gradually restore business operations with enhanced monitoring
4. Confirm no attacker persistence before declaring incident resolved
```

### Phase 6 — Post-Incident Activity
**Lessons learned documentation:**
- Conduct full root cause analysis
- Update incident response playbook
- Implement missing security controls identified during incident
- Report incident to HHS (HIPAA requirement for healthcare breaches)
- Brief executive team on financial and operational impact

---

## Additional Analysis

### Question 1: How could the healthcare company prevent this from occurring again?

| Control | Implementation | Priority |
|---------|----------------|----------|
| Security awareness training | Regular phishing simulation exercises for all staff | 🔴 Critical |
| Email security gateway | Filter and sandbox all email attachments before delivery | 🔴 Critical |
| Offline backups | Maintain air-gapped backups of all critical patient data | 🔴 Critical |
| EDR solution | Deploy endpoint detection on all workstations | 🔴 Critical |
| Network segmentation | Isolate clinical systems from administrative network | 🟡 High |
| Patch management | Regular OS and software patching schedule | 🟡 High |
| MFA enforcement | Multi-factor authentication on all systems | 🟡 High |
| Least privilege | Limit user access to only files they need for their role | 🟡 High |
| Incident response plan | Documented and tested IR playbook before next incident | 🟠 Medium |

### Question 2: Should the company pay the ransom?

**Recommendation: No — with caveats.**

**Arguments against paying:**
- Payment does not guarantee decryption key will work
- Payment funds future criminal operations targeting other organizations
- FBI and CISA officially advise against paying ransoms
- Payment may violate OFAC sanctions if attackers are sanctioned entities
- Paying signals willingness to pay — may invite future attacks

**Arguments for paying (in extreme cases):**
- Patient safety is at immediate risk without access to medical records
- No viable backup exists for recovery
- Cost of paying may be less than extended downtime

**Best practice approach:**
```
1. Do NOT pay immediately — explore all recovery options first
2. Contact FBI Cyber Division — they may have decryption tools
3. Engage ransomware recovery specialists
4. Check nomoreransom.org for free decryption tools
5. Consult legal counsel regarding OFAC compliance before any payment
6. Only consider payment as absolute last resort when patient safety is at stake
```

---

## MITRE ATT&CK Mapping

| Tactic | Technique | Details |
|--------|-----------|---------|
| Initial Access | T1566.001 — Spearphishing Attachment | Phishing emails with malicious attachment sent to employees |
| Execution | T1204.002 — Malicious File | Employee opened and executed the malicious attachment |
| Defense Evasion | T1486 — Data Encrypted for Impact | Ransomware encrypted critical files across systems |
| Command & Control | T1071 — Application Layer Protocol | Malware communicated with attacker C2 infrastructure |
| Impact | T1486 — Data Encrypted for Impact | Critical patient data encrypted, operations shut down |
| Exfiltration | T1041 — Exfiltration Over C2 Channel | Possible data theft before encryption (double extortion) |

---

## Key Takeaways for SOC Analysts

1. **Phishing is still #1** — the most sophisticated ransomware still relies on a human clicking a link or opening an attachment. User training is a technical control.

2. **Speed of containment = scope of damage** — every minute ransomware runs, more files encrypt. The faster you isolate, the smaller the blast radius.

3. **Healthcare = high pressure** — SOC analysts in healthcare environments face unique urgency because delayed response can directly impact patient safety, not just data.

4. **Backups are your most powerful defense** — organizations with clean, tested, offline backups can recover from ransomware without paying. No backups = attacker has leverage.

5. **Document everything** — incident handler journals like this one are legally required for HIPAA breach reporting and form the basis of post-incident analysis.

---

## Incident Handler's Journal Entry

```
Date:        July 23, 2024
Entry:       #1
Description: Documenting a cybersecurity ransomware incident
Tool(s):     None — initial documentation phase

The 5 W's:
  Who:   An organized group of unethical hackers targeting healthcare/transport
  What:  A ransomware security incident encrypting critical patient files
  Where: A small U.S. healthcare clinic providing primary-care services
  When:  Tuesday morning, approximately 9:00 AM
  Why:   Financial motivation — attackers demanded ransom for decryption key.
         Initial access gained via targeted phishing emails containing malicious
         attachments. Once downloaded, malware installed and ransomware deployed.

Additional notes:
  1. How could the company prevent this? → Security awareness training,
     email filtering, offline backups, EDR, network segmentation, MFA.
  2. Should the company pay the ransom? → No. Explore all recovery options
     first. Contact FBI, check nomoreransom.org, engage IR specialists.
```

---

## Skills Demonstrated

- ✅ Incident documentation using the 5 W's framework
- ✅ NIST Incident Response Lifecycle application
- ✅ MITRE ATT&CK technique mapping
- ✅ Ransomware attack analysis and root cause identification
- ✅ Containment, eradication, and recovery planning
- ✅ Security control recommendations based on incident findings
- ✅ Healthcare sector threat landscape awareness (HIPAA implications)
- ✅ Ransom payment decision framework

---

*Part of the [Security Investigations Portfolio](../README.md) — Irvin Matthew Oseo*
