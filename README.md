# 🏠 Home SOC Lab Setup

## 📌 Overview
This repository documents my **Home Security Operations Center (SOC) Lab**, built using **Ubuntu 20.04.6 LTS** and **Windows 10** virtual machines in VirtualBox.  
The lab is designed to simulate real-world security monitoring, log analysis, and incident response tasks that an entry-level SOC Analyst would perform.  

By practicing in this safe, controlled environment, I’m building hands-on skills in **log analysis, network monitoring, system hardening, and malware detection**.  

---

## ⚙️ Lab Components
- **Virtualization:** Oracle VirtualBox  
- **Operating Systems:**
  - Ubuntu 20.04.6 LTS  
  - Windows 10  
- **Networking:** NAT / Host-Only network configuration  
- **Security Tools:**
  - Sysmon + Event Viewer (Windows)  
  - UFW (Ubuntu Firewall)  
  - Wireshark (Packet Capture & Analysis)  

---

## 📂 Projects in This Lab
Each project focuses on a specific SOC analyst skill area:

### 1. Windows 10 Log Collection & Analysis  
- Installed **Sysmon** to enhance Windows event logging.  
- Analyzed process creation, failed logins, and network activity in **Event Viewer**.  
- Practiced identifying suspicious activity that could indicate intrusion attempts.  

### 2. Ubuntu Security Hardening & Log Review  
- Configured **UFW firewall** to allow only required services.  
- Created non-root users and tested sudo access.  
- Reviewed `/var/log/auth.log` for failed logins and brute-force attempts.  

### 3. Network Traffic Capture & Analysis  
- Captured packets with **Wireshark** during normal browsing and test scans.  
- Compared HTTP vs HTTPS traffic.  
- Identified ping sweeps and DNS lookups within packet captures.  

### 4. Malware Persistence Simulation  
- Created a harmless **scheduled task** in Windows (Notepad persistence).  
- Created a **cron job** in Ubuntu (recurring echo command).  
- Detected persistence mechanisms by reviewing system logs.  

---

## 🔍 Future Enhancements
- Integrating a SIEM (Splunk / Wazuh / ELK Stack) for centralized log collection.  
- Writing detection rules to automate alerts for suspicious behavior.  
- Expanding into threat hunting exercises and incident response simulations.  

---

## 📸 Screenshots & Logs
I am documenting each project with screenshots and log samples:  
- **Event Viewer logs** (failed logins, Sysmon events)  
- **Wireshark captures** (normal vs suspicious traffic)  
- **Ubuntu auth.log excerpts**  
- **Persistence detections** (cron jobs & scheduled tasks)  

*(Coming soon in `/Screenshots` and `/Logs` folders)*  

---

## 📎 Related Portfolio Links
- 🌐 [My GitHub Portfolio](https://cscdanielj.github.io)  
- 📁 [Home SOC Lab Setup Repo](https://github.com/cscdanielj/Home-SOC-Lab-Setup)  


