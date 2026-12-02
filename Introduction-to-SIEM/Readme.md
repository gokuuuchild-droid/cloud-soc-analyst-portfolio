<div align="center">

# 🛡️ CLOUD SOC ANALYST PORTFOLIO
### MUSA KHAN — Lahore, Pakistan

*I don't just close alerts. I investigate them like a real SOC Analyst.*

**[GitHub](https://github.com/gokuuuchild-droid) • [TryHackMe](https://tryhackme.com/p/musakhan8)**

---

# 🛡️ TryHackMe: Introduction to SIEM
### Security Information & Event Management

*Cloud SOC Analyst Portfolio | Verified Learning*

**Platform:** TryHackMe
**Room:** Introduction to SIEM
**Completed:** 30 November 2026
**Focus:** SIEM Fundamentals, Log Sources, Log Ingestion, Detection Rules, and Alert Investigation

**[🔗 Room Link](https://tryhackme.com/room/introtosiem)**

---

### ✦ LIVE SIEM INVESTIGATION — DASHBOARD & EVENTS ✦

</div>

![SIEM Dashboard](siem-dashboard.png)

![SIEM Events](siem-events.png)

### 🔍 What I Investigated In These Screenshots?

**1. Top 10 Event Codes**
The dashboard shows which Windows Event Codes are firing the most. Event ID 4625 means failed login, 4688 means new process created. If 4625 suddenly spikes, it means someone is trying to brute-force passwords. I learned to spot this spike in real time.

**2. Top 5 RDP Connections**
RDP is Remote Desktop. Attackers love to use RDP to enter a company. Here I monitored which IPs are connecting via RDP the most. An unknown IP with a high RDP count is a red flag for a SOC Analyst.

**3. MITRE ATT&CK Mapping**
Every alert is mapped to MITRE ATT&CK techniques. This tells me exactly what the attacker is trying to do - Is he trying to get initial access? Is he trying to run malware? Is he trying to steal data?

**4. Process & Events Logs - Event ID 4688**
In the events table, I investigated Event ID 4688 - Process Creation. I checked which process was created, at what time, by which user, and from which log source. `chrome.exe`, `cmd.exe`, `svchost.exe` - all normal processes, but if `cmd.exe` is launched by an unknown process, that is suspicious.

> **What HR Should See Here:** I know how to read a SIEM dashboard, correlate events, and spot the real threat inside thousands of normal logs.

<div align="center">

---

</div>

### 🎯 Objectives

- Understand why organizations centralize logs in a SIEM.
- Learn the difference between host-centric and network-centric logs.
- Understand log parsing, normalization, and correlation.
- Identify common log sources and ingestion methods.
- Understand how detection rules trigger alerts.
- Practice investigating alerts and deciding whether they are true or false positives.

### 🧠 Key Concepts Learned

**SIEM**
Security Information and Event Management (SIEM) platforms centralize logs from multiple sources, normalize and correlate events, apply detection rules, and provide alerts and dashboards for analysts.

**SIEM Capabilities**
- Centralized log collection
- Parsing and normalization
- Event correlation
- Detection rules and real-time alerting
- Dashboards and reporting
- Search and investigation

**Log Sources Reviewed**
- **Windows:** Event Viewer and Windows Event IDs
- **Linux:** Authentication, cron, kernel, and web-server logs
- **Web servers:** HTTP requests, responses, status codes, client IPs, and requested paths

### 🔄 Log Ingestion Methods

1. **Agent / Forwarder**
2. **Syslog**
3. **Manual upload**
4. **Listening-port forwarding**

### 🚨 Detection Rules

Detection rules use conditions on fields and values to trigger alerts. Examples studied included repeated failed logins, log-clearing events, and process-creation activity.

### 🔍 Alert Investigation Workflow

1. Review the alert and its triggering rule.
2. Examine the associated event and relevant fields.
3. Check timestamp, hostname, username, process, and context.
4. Determine whether the activity is a true positive or false positive.
5. Document findings and follow escalation and response procedures.

### 🧪 Hands-on Lab: Suspicious Process Alert

**Scenario:** The lab generated a suspicious activity alert. I examined the associated process-creation event and compared the process name with the detection rule.

| Field | Finding |
| --- | --- |
| Event ID | 4688 (Process Creation) |
| Hostname | HR_02 |
| Username | Chris |
| Process | cudominer.exe |
| Process Path | C:\Users\Chris\temp\cudominer.exe |
| Rule-Matched Term | miner |
| Assessment | True Positive in the lab scenario |

**Investigation Summary:** The process-creation event showed `cudominer.exe` running under the user Chris on host HR_02. The detection rule matched the term `miner` in the suspicious process name. Based on the lab context, I classified the event as a true positive.

> This is a simulated training environment. A process name alone is not proof of malicious activity in a real environment. Analysts should validate surrounding context and follow incident-response procedures.

### ✅ Takeaways

- A single event may not tell the full story; context and correlation matter.
- SIEM alerts are leads that require investigation, not automatic proof of an incident.
- Field-value pairs help analysts search and validate events.
- Understanding log sources and ingestion helps troubleshoot missing telemetry.
- Detection rules should be reviewed and tuned carefully to reduce false positives without losing useful detection coverage.

<div align="center">

---

# 🛡️ SOC SIMULATOR
### Security Breach Prevented

*TryHackMe | Verified Performance*

---

### ✦ RUN 02 — PERFECT RUN ✦

</div>

![Victory](Screenshot_20261202-193344.png)

![Result](Screenshot_20261202-183831.png)

<div align="center">

> 🔗 **[Verify Official Report — Run 02](https://tryhackme.com/soc-sim/public-summary/4341dc50e2415b953b73922aba2eb962bf6dd48bfa32fe2efe5fe1c1f3cf3b3c958916ff0086aa68832346622ceffa82)**

</div>

### 🔍 What Was Inside These Alerts?

**In Run 02, 5 critical alerts were received and every single one was handled with 100% accuracy.**

**1. Phishing Email Alert**
An employee received an email that looked like a legitimate bank email. I checked the sender domain and the real destination URL behind the link. Both were spoofed. I correctly marked it as a **True Positive** and escalated it.

**2. Suspicious Login Alert**
A user account was logging in from an unusual location. I checked the login time, IP address, and device details. It was not a normal login, it was an attacker attempt. Marked as **True Positive**.

**3. Malicious File Download Alert**
A system was attempting to download a file that did not match any normal business activity. I analyzed the file source and its behaviour. It was an attempt to drop malware on the endpoint.

**4. Benign / False Positive Alerts**
The remaining alerts looked malicious at first, but were actually normal activity, like a legitimate software update. I correctly identified them as **False Positives** to save SOC time.

**My Method:** Alert Received → Logs Reviewed → IP / Domain / File Analyzed → User Behaviour Checked → Decision Made → Alert Closed

> In this run, **not a single alert was misclassified.** That is why this is called the **Perfect Run.**

<div align="center">

---

### ✦ RUN 01 — FOUNDATION RUN ✦

</div>

![Victory](Screenshot_20261128-130933.png)

![Result](Screenshot_20261202-183851.png)

<div align="center">

> 🔗 **[Verify Official Report — Run 01](https://tryhackme.com/soc-sim/public-summary/2ec7c72f4d9787598299fe484655f3fb7c041693b026b33eb186c8f79af86ed313e5785bfb31188f08d50666f5c4f666)**

</div>

### 🔍 What Was Inside These Alerts?

**In Run 01, 36 alerts were received. This was my first full SOC shift and it taught me the most.**

**1. Phishing Campaign**
Multiple employees received similar phishing emails on the same day. Some had fake invoices, others had fake password reset links. I investigated each email one by one. This is where I gained real hands-on practice in identifying phishing.

**2. Multiple Failed Logins — Brute Force Attempt**
The same account was hit with repeated wrong password attempts. I analyzed where the attempts were coming from and how long they had been running. I marked it as a True Positive and reported it for blocking.

**3. Suspicious Process / Malware Behaviour**
A process was running that was not a normal Windows process. It was silently trying to connect to the internet. I checked its parent process and network connection. It was a clear case of malware behaviour.

**4. Noise / False Positive Alerts**
Many alerts were triggered by normal activity, like an antivirus update or a developer's legitimate tool. I learned that not every alert is an attack. Marking them as False Positives is just as important as catching True Positives.

**What I Learned:** 36 alerts means making 36 decisions. Every time you have to be both fast and accurate. The biggest skill in a SOC is not just using tools, it is making the right decision at the right time under pressure.

<div align="center">

---

### 🧠 MY SOC SKILLS

**Alert Triage • Phishing Analysis • SIEM Investigation**
**Incident Response • Log Analysis • Threat Intelligence**
**True Positive vs False Positive • MTTR & Dwell Time Management • MITRE ATT&CK**

---

### 🛠️ Skills Practiced

- SIEM fundamentals
- Log-source interpretation
- Event ID interpretation
- Detection-rule reasoning
- Alert triage
- Process-event investigation
- True-positive / false-positive classification
- Investigation documentation

---

### 🏁 Completion

**Status:** Completed — Introduction to SIEM + SOC Simulator
**Date:** 30 November 2026
**Next Step:** Advanced SIEM Investigations & Cloud SOC

---

**MUSA KHAN** • *Cloud SOC Analyst* • *Lahore, Pakistan*
**[GitHub](https://github.com/gokuuuchild-droid) • [TryHackMe](https://tryhackme.com/p/musakhan8)**

*All Results Are 100% Verifiable Through Official TryHackMe Public Reports.*

</div>
