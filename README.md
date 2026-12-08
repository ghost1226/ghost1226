<div align="center">

<img
  src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0b0f14,60:1a1f27,100:e8a33d&text=Joseph%20Singletary&fontColor=ffffff&fontSize=45&fontAlignY=35&desc=SOC%20Operations%20%7C%20Identity%20Security%20%7C%20AI%20Security%20Agents&descAlignY=55&descSize=17&animation=fadeIn"
  width="100%"
  alt="Joseph Singletary"
/>

<img src="assets/headshot.png" width="150" alt="Joseph Singletary"/>

<h3>Hi, I'm Joseph</h3>

<strong>Programmer • Cybersecurity Professional • AI Engineer</strong>

<p>
B.S. Information Technology @ UMass Boston • CompTIA Security+
</p>

<p>
I build and document security projects across <strong>SOC operations, identity security, cloud security, automation, and AI agents</strong>.
My background combines military leadership, technical troubleshooting, and hands-on lab work.
</p>

<br>

<a href="https://www.linkedin.com/in/josephsingletary1/">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
&nbsp;
<a href="https://github.com/ghost1226?tab=repositories">
  <img src="https://img.shields.io/badge/Projects-Explore-181717?style=for-the-badge&logo=github&logoColor=white" alt="Projects"/>
</a>

</div>

---

# Featured Projects

<table>
<tr>
<td valign="top">

<h3>Countersign: Layer Zero — AI Agent for ITDR</h3>

An AI agent for **Identity Threat Detection and Response**. It investigates risky Microsoft Entra ID sign-ins the way a SOC analyst would, and **never acts without a human's sign-off**.

#### What I Built

- Investigator + Adjudicator agents that pull profile, sign-ins, device trust, directory audits and risk report into one evidence dossier
- Verdicts (Compromised, Suspicious, False Positive, Insufficient Data) with confidence and MITRE ATT&CK techniques
- Containment steps an analyst approves, edits or rejects, every decision written to an audit log
- An anonymization gate and a code guard against false "all clear" calls on thin evidence
- Offline mode with no API key, plus public attack data from Splunk's attack_data
- A Streamlit analyst console with a hands-free voice mode
- 730 tests on Windows and Ubuntu in GitHub Actions

#### Results

30 evaluation runs, 0 failed • 100% attack-vs-benign detection • 0 of 9 benign runs flagged • 80% exact verdict accuracy

#### Demonstrates

`AI Agents` `Identity Security` `Microsoft Entra ID` `Detection Engineering`  
`MITRE ATT&CK` `Python` `Streamlit` `CI/CD` `Human-in-the-Loop`

<br>

<a href="https://github.com/ghost1226/itdr-agent">
  <img src="https://img.shields.io/badge/View_Project-181717?style=for-the-badge&logo=github&logoColor=white" alt="View Project"/>
</a>

</td>
</tr>
<tr>
<td valign="top">

<h3>OSINT Project — Passive ESP32 BLE Scanner</h3>

A listen-only Bluetooth Low Energy scanner on an ESP32 that counts and lists nearby devices. It **never sends a scan request, connects, pairs or advertises**, and hashes device addresses with a fresh salt every boot.

#### What I Built

- Passive NimBLE scanning with a 10-second summary and per-device CSV logging
- Optional OLED live view and microSD logging, switched by build flags
- Address hashing on by default, for privacy
- 21 native unit tests, clean builds on ESP32-S3 and classic ESP32 with all warnings on

#### Demonstrates

`ESP32` `Bluetooth LE` `C++` `PlatformIO` `Embedded Security` `Privacy by Design`

<br>

<a href="https://github.com/ghost1226/osint-project">
  <img src="https://img.shields.io/badge/View_Project-181717?style=for-the-badge&logo=github&logoColor=white" alt="View Project"/>
</a>

</td>
</tr>
</table>

---

# Security Experience

### Junior Information Security Analyst — University Network Security Operations Center

Hands-on security operations work since 2026:

- Triage and investigate identity, email and endpoint alerts
- Analyze phishing: headers, SPF / DKIM / DMARC, URL and file reputation
- Support vulnerability management with scheduled agent scans and remediation plans
- Hypothesis-driven threat hunting using CVE / NVD, CVSS and EPSS
- Firewall, DNS / DHCP and MFA / hardware security key work
- Document investigations and write threat-hunt reports

### Security Tools

![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Microsoft Defender](https://img.shields.io/badge/Microsoft_Defender-0078D4?style=flat-square&logo=microsoft&logoColor=white) ![Tenable](https://img.shields.io/badge/Tenable-00B388?style=flat-square) ![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white) ![Palo Alto Networks](https://img.shields.io/badge/Palo_Alto_Networks-FA582D?style=flat-square&logo=paloaltonetworks&logoColor=white)

---

# Selected Work

<table>
<tr>
<td width="50%" valign="top">

<h3>Automated SOC Home Lab</h3>

Virtualized SOC lab with a pfSense edge firewall and Windows 10, Ubuntu and Kali Linux endpoints: network segmentation, endpoint setup and firewall configuration.

`VirtualBox` `pfSense` `SOC Lab` `Kali Linux`

</td>
<td width="50%" valign="top">

<h3>Serverless Malware Analysis Sandbox</h3>

A cost-effective malware analysis sandbox on AWS Lambda and Amazon S3, built around automation and cloud security workflows.

`AWS Lambda` `Amazon S3` `Python` `Malware Analysis`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>Penetration Testing Report</h3>

Recon, enumeration, exploitation and reporting on an isolated network. Findings included command injection, weak passwords, exposed SSH files and SMB risks.

`Nmap` `Burp Suite` `Metasploit` `John the Ripper`

</td>
<td width="50%" valign="top">

<h3>Splunk Configuration Issue Resolution</h3>

Found a modified Splunk config, reviewed Linux permissions, verified integrity with md5sum, restored and backed it up, and recommended stronger access controls.

`Splunk` `Linux` `File Integrity` `Hardening`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>IT Pre-Onboarding Runbook</h3>

Domain join, users and groups, shared folders, Group Policy, Event Viewer checks and PowerShell verification for a new employee.

`Active Directory` `Group Policy` `PowerShell`

<a href="https://github.com/ghost1226/Runbook-for-IT-Pre-Onboarding-Process">
  <img src="https://img.shields.io/badge/View_Runbook-181717?style=flat-square&logo=github&logoColor=white" alt="View Runbook"/>
</a>

</td>
<td width="50%" valign="top">

<h3>OSINT / Google Dorking Recon</h3>

Public-source research with advanced search operators, public documents, SEC filings and source verification.

`OSINT` `Google Dorking` `Reconnaissance`

</td>
</tr>
</table>

---

# Technical Toolkit

<div align="center">

<h3>Languages</h3>

<img src="https://skillicons.dev/icons?i=python,bash,powershell&theme=dark" alt="Languages"/>

<h3>Cloud & Systems</h3>

<img src="https://skillicons.dev/icons?i=azure,aws,linux,ubuntu,windows&theme=dark" alt="Cloud and Systems"/>

<h3>Development</h3>

<img src="https://skillicons.dev/icons?i=git,github,githubactions,vscode&theme=dark" alt="Development"/>

</div>

<br>

<table>
<tr>
<td width="28%"><b>Security Operations</b></td>
<td>SOC Operations • Splunk • Alert Investigation • Vulnerability Assessment • Incident Documentation</td>
</tr>
<tr>
<td><b>Offensive Security</b></td>
<td>Nmap • Burp Suite • Metasploit • John the Ripper • OSINT</td>
</tr>
<tr>
<td><b>Cloud & Infrastructure</b></td>
<td>Azure • Microsoft Entra ID • AWS Lambda • S3 • IAM • VPC • Windows Server • Active Directory • pfSense</td>
</tr>
<tr>
<td><b>AI & Automation</b></td>
<td>AI Agents • Human-in-the-Loop Design • Python Automation • GitHub Actions</td>
</tr>
</table>

---

# Certifications & Education

<div align="center">

<img src="https://img.shields.io/badge/CompTIA-Security%2B-EA1D2C?style=for-the-badge&logo=comptia&logoColor=white" alt="CompTIA Security+"/>

<br><br>

<strong>CompTIA Security+</strong> • <strong>Fullstack Academy Cybersecurity Analyst Bootcamp</strong><br>
<strong>B.S. Information Technology</strong>, University of Massachusetts Boston (in progress)

</div>

---

<div align="center">

<h3>Investigate it. Prove it. Keep a human in charge.</h3>

<img
  src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:0b0f14,60:1a1f27,100:e8a33d"
  width="100%"
  alt="Footer"
/>

</div>
