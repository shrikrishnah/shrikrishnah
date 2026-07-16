# 👋 Hi, I'm Shrikrishna Hegde

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=00F7FF&center=true&vCenter=true&width=650&lines=Cybersecurity+%26+AI-Focused+Engineer;Penetration+Testing+%E2%80%A2+VAPT+%E2%80%A2+OSINT+Automation;Cloud+Security+%E2%80%A2+AI-Integrated+Security+Tooling;SOC+%26+Defensive+Security+Learner" />
</p>

🎓 Information Science & Engineering (Class of 2027) — RNS Institute of Technology | CGPA: 9.345/10  
🔐 Offensive + Defensive Security · Cloud Security · AI-Driven Security Ops  
📍 Bengaluru, India  

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Top_2%25-C11111?style=for-the-badge&logo=tryhackme&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jr_Penetration_Tester-THM-9FEF00?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/SOC_Level_1-THM-1E90FF?style=for-the-badge"/>
</p>

---

## 🧑‍💻 About Me

Cybersecurity and AI-focused engineer with hands-on experience across **penetration testing, vulnerability assessment, OSINT automation, incident response, and AI-integrated security tooling**.

I hold **dual TryHackMe certifications** — *Jr Penetration Tester* (offensive security) and *SOC Level 1* (threat detection, SIEM analysis, incident response) — and I've led a **65-member team** as Team Captain on a live security engagement. Outside of that, I build my own tooling: **CloudScan**, an AI-assisted AWS security scanner, and **UZUMAKI**, an automated recon & threat-intelligence framework.

🌱 Currently deepening **cloud security** and **AI/LLM security** — bridging offensive skills with the emerging AI attack surface.  
🎯 Open to roles in cybersecurity engineering, offensive/defensive security, and AI-driven security operations.

---

## 🔐 Cybersecurity Toolkit

### 🌐 Web Application Pentesting
![Burp Suite](https://img.shields.io/badge/Burp_Suite_Pro-FF6633?style=for-the-badge)
![SQLMap](https://img.shields.io/badge/SQLMap-CC2927?style=for-the-badge)
![WFuzz](https://img.shields.io/badge/WFuzz-000000?style=for-the-badge)
![Wapiti](https://img.shields.io/badge/Wapiti-228B22?style=for-the-badge)

OWASP Top 10 • VAPT • Web Application Security

### 🔎 Reconnaissance & Enumeration
![Nmap](https://img.shields.io/badge/Nmap-004170?style=for-the-badge)
![FFUF](https://img.shields.io/badge/FFUF-000000?style=for-the-badge)
![theHarvester](https://img.shields.io/badge/theHarvester-4B0082?style=for-the-badge)

Shodan • Censys • Subdomain Enumeration • DNS/WHOIS/SSL Recon

### 💣 Exploitation & Post-Exploitation
![Metasploit](https://img.shields.io/badge/Metasploit-2E2E2E?style=for-the-badge)
![Responder](https://img.shields.io/badge/Responder-6A5ACD?style=for-the-badge)
![Hashcat](https://img.shields.io/badge/Hashcat-FF6F00?style=for-the-badge)

### 🛡️ SOC & Defensive Security
SIEM Analysis • Log Monitoring • Threat Detection • Alert Triage • Network Traffic Analysis  
Splunk *(conceptual)* • Wireshark *(conceptual)* • Nessus *(conceptual)*

### ☁️ Cloud Security
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
IAM • S3 • EC2 • CloudTrail • IMDSv2 • Security Posture Auditing (boto3)

### 🤖 AI & Automation
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
Pandas • boto3 • asyncio • API Integration • CLI Tooling • Bash • LLM-Assisted Threat Analysis • Automated Reporting

### 🖥️ Environment & Development
Kali Linux • Linux CLI • Git • Node.js • MySQL • JavaScript • HTML/CSS

---

## 💼 Experience

### 🔐 Cyber Security Analyst — Uptoskills *(Dec 2025 – Mar 2026)*
*Remote Internship · Cybersecurity*
- Led **65 interns as Team Captain** across a live engagement — designed task-assignment and escalation workflows, tracked milestones across 4 concurrent assessment streams, and ensured on-schedule delivery of vulnerability reports.
- Conducted vulnerability assessments across multiple lab environments with **CVSS severity scoring, root-cause analysis, and actionable remediation** for each finding.
- Standardised security report templates and documentation procedures team-wide — improved consistency, reduced review cycles, and produced client-ready reports tracking findings and remediation status.

### 💻 Web Developer — Vault Of Codes *(Oct 2025)*
*Remote Internship · Software Development*
- Designed and deployed a full-stack production website for **EditKaro.in**, shipping on deadline with zero critical post-launch defects.
- Built and launched **Focus-Fire**, a cross-platform student productivity app (Pomodoro timer + AI-assisted website blocker), from problem identification through MVP and user-driven iteration.

---

## 🚀 Featured Projects

### ☁️ CloudScan — AI-Powered AWS Cloud Security Scanner
`Python` · `boto3` · `AWS` · `asyncio`
- Cloud security posture scanner auditing **IAM, S3, EC2, and CloudTrail** for misconfigurations — MFA gaps, access-key age, wildcard-admin & privilege-escalation policies, public buckets, open security groups, IMDSv2, and secrets in EC2 user-data — with severity-scored findings and remediation guidance.
- Real-time, event-driven monitoring layer (**CloudTrail → EventBridge → SQS**) with an asyncio correlation engine that detects multi-step attack sequences (privilege escalation, CloudTrail tampering) and streams alerts to a live WebSocket dashboard.
- **LLM enrichment layer (Google Gemini)** for contextual risk scoring and attack scenarios — deterministic rule-based detection with AI as additive enrichment; multi-format reporting (JSON/CSV/HTML/PDF), pytest + moto test suite, and GitHub Actions CI.

### 🌀 UZUMAKI — AI-Augmented Recon & Threat Intelligence Framework
`Python` · `OSINT` · `AI Automation`
- Modular Python automation framework for attack-surface mapping — subdomain enumeration, DNS/WHOIS/SSL recon, technology fingerprinting, and Shodan/Censys API queries unified into a single pipeline with AI-assisted pattern recognition and risk prioritization.
- Automated HTML/PDF report generation turning raw intelligence into analyst-ready findings, with an extensible architecture that supports new AI/data-source modules without touching core pipeline logic.

### 🖥️ Cybersecurity Threat & Incident Management System
`Node.js` · `MySQL` · `JavaScript`
- Secure, real-time SOC-simulation web app with threat monitoring, incident logging, CVSS-based severity classification, a threat-categorization engine, and an executive reporting dashboard — full-stack security engineering + incident-response workflow design.

---

## 🎓 Education

**RNS Institute of Technology, Bengaluru** — *B.E. Information Science & Engineering* (2023 – 2027) · **CGPA 9.345/10**  
Relevant coursework: Network Security, Operating Systems, DBMS, Computer Networks, OOP, Web Technologies

---

## 🏆 Certifications

- **SOC Level 1** — TryHackMe *(Jul 2026)* · `THM-PXJHP51TXE`
- **Jr Penetration Tester** — TryHackMe *(Apr 2026)* · `THM-7U7LACMCTQ`
- **AWS Cloud Practitioner Essentials** — AWS (foundational course)
- **Cybersecurity Analyst Job Simulation** — Forage
- **Foundations of Cybersecurity** — Google / Coursera
- **Web Fundamentals & Pre Security** — TryHackMe
- **Computer Networks & Network Security** · Networking Basics

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=shrikrishnah&show_icons=true&theme=tokyonight" height="160"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=shrikrishnah&layout=compact&theme=tokyonight" height="160"/>
</p>

---

## 📫 Connect With Me

<p align="center">
  <a href="mailto:hegdekrishna43@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/shrikrishna-s-hegde/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/shrikrishnah">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=shrikrishnah&label=Profile+Views&color=0e75b6&style=flat" />
</p>

---

<p align="center">
  <i>Offensive + Defensive Security · Cloud Security · AI-Driven Security Operations</i>
</p>
