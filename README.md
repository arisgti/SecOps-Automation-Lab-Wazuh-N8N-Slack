
# Wazuh Home Lab 🔐

## 🔍 What is Wazuh?

Wazuh is an open-source security platform designed for threat detection, monitoring, and incident response. It collects and analyzes logs from systems, applications, and network devices to identify suspicious activities and potential security threats.

Wazuh provides key capabilities such as:
- Log analysis
- Intrusion detection
- File Integrity Monitoring (FIM)
- Vulnerability detection
- Security event correlation

---

## 🎯 Project Focus

This project focuses on simulating and detecting a **Brute Force attack** using Wazuh.

The attack is performed using **Hydra** from a Kali Linux machine, targeting an SSH service. The goal is to generate repeated failed login attempts and observe how Wazuh detects and alerts on this activity.

---

## 🌐 Lab Environment

- **Wazuh Server (Dashboard):** 192.168.198.135  
- **Wazuh Client (Host/Target):** 192.168.198.134  
- **Target User Account:** `testaccnt`  
- **Adversary Machine:** Kali Linux (Hydra)  
- **Target Service:** SSH  

---

## ⚔️ Attack Overview

A brute force attack is a technique where an attacker attempts to gain unauthorized access by trying multiple username and password combinations.

In this lab:
- Hydra is used to automate login attempts
- The SSH service logs authentication failures
- Wazuh monitors these logs and detects suspicious behavior
- Email alerts are configured to notify when suspicious activity is detected

---

## 🧪 Lab Setup

1. Installed and configured Wazuh server on **192.168.198.135**
2. Installed Wazuh agent on **192.168.198.134**
3. Enabled SSH service on the target machine
4. Created a test user account: `testaccnt`
5. Configured **email notification alerts** in Wazuh

---

## ⚡ Attack Simulation

Command used: hydra -l testaccnt -P passwordlist.txt 192.168.198.134 ssh
AlertLogs.PNG


## 📌 Notes:

- `testaccnt` → target user account  
- `passwordlist.txt` → a **dummy collection of passwords used for testing purposes only**  
- The command performs repeated SSH login attempts against the target system
![Brute Force Command](BruteForceCmd.PNG)
  ---

## 📊 Detection & Results

- Multiple failed login attempts are generated on the target system
![Threat Hunting](ThreatHuntingEvent.PNG)
 
- Wazuh collects and analyzes authentication logs
- Logs show repeated login failures targeting the `testaccnt` account
  ![Alert Logs](AlertLogs.PNG)

  
- Alerts are triggered indicating possible brute force activity
  ![Inspect Details](InspectDetails.PNG)

 
- ✅ **Email notifications were successfully received when the alerts were triggered**
     ![Email Alert](EmailAlertNotif.PNG)

## ✅ Conclusion

This lab demonstrates how Wazuh can effectively detect brute force attacks by monitoring authentication logs and identifying suspicious patterns such as repeated failed login attempts.

The addition of email alerting enhances real-time monitoring by notifying administrators immediately when suspicious activity occurs.

Using Hydra allows simulation of real-world attack behavior in a controlled home lab environment, helping improve detection and analysis skills.

## 🎥 Simulation Brute Force Attack Demo

[![Watch the video](https://img.youtube.com/vi/BYeje_XXpkc/0.jpg)](https://youtu.be/BYeje_XXpkc)

