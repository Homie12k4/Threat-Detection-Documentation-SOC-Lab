# Threat Detection & Documentation — Home SOC Lab

This repository documents my home security operations center (SOC) lab, a hands-on environment built to simulate and practice core security analyst skills. By using **VirtualBox**, **Ubuntu 20.04**, and **Windows 10** virtual machines, I'm able to safely perform key tasks like log analysis, network monitoring, and threat simulation.

The goal of this project is to create a portfolio-ready demonstration of practical skills in a controlled lab environment.

---

##  **Core Skills Demonstrated**

This lab provides a framework to showcase the following hands-on skills:

* **Log Analysis & Monitoring:** Using native operating system tools and specialized software to collect, review, and interpret system events.
* **Threat Detection:** Identifying signs of malicious activity, such as suspicious processes, authentication failures, and persistence mechanisms.
* **Network Forensics:** Capturing and analyzing network traffic to identify anomalies and understand attacker behavior.
* **System Hardening:** Implementing basic security configurations to reduce the attack surface of a system.
* **Incident Documentation:** Creating detailed reports and documentation to outline threat detections, analysis, and remediation steps.

---

## **Lab Components**

| Component | Description |
| :--- | :--- |
| **Virtualization** | Oracle VirtualBox |
| **Operating Systems** | Ubuntu 20.04.6 LTS (Server), Windows 10 Pro |
| **Networking** | Configured with a NAT network for internet access and a Host-Only network for internal communication and attacker-victim simulation. |
| **Security Tools** | **Windows:** Sysmon, Event Viewer <br> **Ubuntu:** UFW (Uncomplicated Firewall) <br> **Both:** Wireshark (Packet Capture & Analysis) |

---

##  **Lab Projects & Scenarios**

Each project is a practical exercise in a specific SOC analyst skill area. I've documented my methodology and findings for each scenario.

### 1. Windows Host Monitoring & Threat Simulation

* **Objective:** Configure a Windows 10 host for enhanced security logging and simulate common attack techniques.
* **Methodology:**
    * Installed and configured **Sysmon** with a custom configuration to log process creation, network connections, and file modifications.
    * Simulated a common **persistence technique** by creating a scheduled task that executes a non-malicious program.
    * Reviewed logs in **Event Viewer** and Sysmon to detect and document the persistence mechanism.
* **Deliverables:** Screenshots of Sysmon events and an analysis of the persistence detection, located in the Reports and Screenshots directories.

### 2. Linux Log Analysis & Security Hardening

* **Objective:** Harden an Ubuntu server and review logs to detect authentication-based attacks.
* **Methodology:**
    * Configured the **UFW firewall** to allow only essential services (e.g., SSH, HTTP).
    * Used a separate machine to simulate a **brute-force attack** against the Ubuntu server.
    * Monitored the `/var/log/auth.log` file to identify and document repeated failed login attempts.
* **Deliverables:** An excerpt from `auth.log` showing the failed attempts and a brief report outlining the detection, located in Logs and Reports directory.

### 3. Network Traffic Analysis with Wireshark

* **Objective:** Capture and analyze network traffic to understand protocol behavior and identify suspicious activity.
* **Methodology:**
    * Captured packets during normal web browsing to compare **HTTP vs. HTTPS traffic**.
    * Used `nmap` to perform a **ping sweep** and detected the resulting ICMP traffic in Wireshark.
    * Practiced filtering and analyzing packets to identify source/destination IPs, protocols, and payloads.
* **Deliverables:** Annotated Wireshark capture screenshots showing the difference between encrypted and unencrypted traffic and the detection of the ping sweep, located in the Screenshots directory.

---

##  **Future Enhancements**

I plan to expand this lab's capabilities to include more advanced security concepts:

* **SIEM Integration:** Integrating an open-source SIEM (e.g., Wazuh or Splunk) to centralize log collection, automate alerting, and enable powerful threat hunting queries.
* **Advanced Threat Simulation:** Simulating more sophisticated attacks, such as command-and-control (C2) traffic or fileless malware.
* **Incident Response Workflow:** Creating a full incident response (IR) process, from initial detection and investigation to containment and remediation.

---

##  **Repository Structure**

* `README.md`: This file, a high-level overview of the lab, its components, and projects.
* `_Documentation/`: (Suggested) Directory for setup guides, notes, and diagrams.
* `Reports/`: Detailed write-ups for each project, serving as mini-investigation reports.
* `Logs/`: Raw log files and code samples (e.g., Sysmon configurations, firewall rules, log excerpts).
* `Screenshots/`: Visual evidence of detections and configurations.

---
