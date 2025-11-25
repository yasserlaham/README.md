# README.md
README.md
# 🔍 Syrian Spyware Incident – Full Log Analysis Project (2024)

This repository contains a complete, professional log analysis project investigating a **spyware attack targeting Syrian users in 2024**.  
The project includes:  
✔ Detailed incident description  
✔ Sysmon, Network Logs, and Data Exfiltration Evidence  
✔ Visual charts and analysis graphs  
✔ Indicators of Compromise (IOCs)  
✔ SOC-style recommendations  
✔ Full PDF report

---

## 📘 Project Summary

In late 2024, a malicious APK named **PerformanceBooster.apk** was distributed inside Syria via Telegram and untrusted websites.  
This spyware collected user data, uploaded media files to a remote server, and maintained persistent communication with a C2 server.

This project demonstrates full log analysis performed using:

- **Sysmon Logs**
- **Network Traffic Logs**
- **ELK Stack (Elastic – Logstash – Kibana)**
- **Data Exfiltration Records**

---

## 📊 Visual Analysis (Charts Included)

The PDF report contains the following visualizations:
- 📈 C2 Connections Over Time  
- 📉 Data Exfiltration File Sizes  
- 📊 Suspicious Process Activity Frequency  

These visuals clearly demonstrate the spyware behavior.

---

## 🛑 Indicators of Compromise (IOCs)

| Type | Value |
|------|--------|
| Malicious Process | sys_perfmon.exe |
| SHA-256 Hash | e4f2c99ab12d9a12099ffaf83391ddc9 |
| C2 Server | 185.203.118.55 |
| Port | 8082 |
| User-Agent | android-sync/3.1 |
| APK Name | PerformanceBooster.apk |

---

## 📥 Download the Full Report

You can download the complete PDF here:

👉 **Full_Syrian_Spyware_Log_Analysis_Report.pdf**

(Upload the file into this repository and GitHub will generate a download button automatically.)

---

## 🧑‍💻 Skills Demonstrated

This project highlights:
- Threat Hunting  
- Log Analysis  
- SOC Investigation Process  
- Incident Response  
- IoC Extraction  
- Forensic Thinking  
- Network Traffic Analysis  

---

## 📌 Author
**Yasser Laham**  
Cybersecurity & SOC Analyst  
Saudi Arabia 🇸🇦 | Syria 🇸🇾

---

## ⭐ If you found this useful, don't forget to star the repo!
