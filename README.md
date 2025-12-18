# Security Analyst SOC Lab – Wazuh

## 📌 Overview
This repository documents a hands-on **Security Operations Center (SOC)** lab series using **Wazuh** as the primary SIEM/XDR platform.  
The project covers **endpoint monitoring, malware detection, Sysmon tuning, threat hunting, and adversary simulation** on Windows systems.

The lab is divided into **three progressive parts**, starting from basic Wazuh deployment to advanced detection engineering and attack simulation.

---

## 🛠️ Technologies Used
- **Wazuh SIEM / XDR**
- **Windows 10/11 Endpoints**
- **Sysmon (Microsoft Sysinternals)**
- **VirusTotal API**
- **Windows Defender**
- **PowerShell Logging**
- **APT Simulator (Nextron Systems)**
- **PSGumshoe**
- **VirtualBox / VMware**

---

## 🧪 Lab Architecture
- **Wazuh Server** (OVA deployment)
- **Windows Endpoint(s)** with Wazuh Agent
- Centralized log ingestion and analysis
- Real-time file integrity monitoring (FIM)
- Custom detection rules and threat intelligence integrations

---

## 📚 Lab Breakdown

---

## 🔹 Part 1: Wazuh Setup & Malware Detection

### Objectives
- Deploy Wazuh using a pre-built OVA
- Install and register Windows agents
- Enable Sysmon log ingestion
- Detect credential-dumping activity using **Mimikatz**
- Implement **File Integrity Monitoring (FIM)** and **CDB lists**

### Key Topics
- Wazuh agent deployment
- Sysmon event ingestion
- Custom Wazuh rules
- Malware detection using file hashes
- Mimikatz attack simulation

### Detection Techniques
- Sysmon Event IDs (1, 8, 10)
- Process injection detection
- Known malware hash detection via CDB lists

---

## 🔹 Part 2: VirusTotal, Defender & PowerShell Logging

### Objectives
- Integrate **VirusTotal** with Wazuh
- Enable **full log archiving**
- Collect Windows Defender logs
- Enable PowerShell Operational & Script Block logging
- Use Wazuh as a full SIEM for investigations

### Key Topics
- VirusTotal API integration
- EICAR malware testing
- Windows Defender telemetry
- PowerShell attack visibility
- wazuh-archives index creation

### Outcomes
- Automatic malware reputation checks
- Improved threat hunting capability
- Centralized visibility into endpoint activity

---

## 🔹 Part 3: Sysmon Tuning, Custom Rules & APT Simulation

### Objectives
- Tune Sysmon to reduce noise
- Use **Sysmon Modular** configurations
- Apply **PSGumshoe** for Sysmon analysis
- Import SOCFortress custom rules
- Simulate advanced attacks using **APT Simulator**

### Key Topics
- Sysmon Event ID tuning
- False-positive reduction
- Detection engineering
- Adversary emulation
- MITRE ATT&CK mapping

### Tools Used
- Sysmon Modular (Olaf Hartong)
- PSGumshoe PowerShell module
- SOCFortress Wazuh rules
- Nextron Systems APT Simulator

---

## 🧠 Skills Demonstrated
- SIEM deployment & management
- Detection engineering
- Threat hunting
- Malware analysis
- Log correlation
- Blue team operations
- Incident investigation

---

## 📈 MITRE ATT&CK Coverage (Examples)
- **T1204.002** – User Execution
- **T1003** – Credential Dumping
- **T1059** – Command and Scripting Interpreter
- **T1046** – Network Service Discovery
- **T1055** – Process Injection

---

## 🚀 Future Enhancements
- Elastic/Kibana threat hunting dashboards
- SOAR automation
- Active response scripting
- Additional APT simulations
- Cloud endpoint integration

---

## ⚠️ Disclaimer
This lab is for **educational and defensive security purposes only**.  
All malware samples and attack simulations were performed in an isolated lab environment.

---

## 📎 References
- https://wazuh.com
- https://github.com/olafhartong/sysmon-modular
- https://github.com/PSGumshoe/PSGumshoe
- https://github.com/socfortress/Wazuh-Rules
- https://github.com/NextronSystems/APTSimulator

---

## 👤 Author
**Mehdi Modiri**  
Security Analyst | SOC | Blue Team  
