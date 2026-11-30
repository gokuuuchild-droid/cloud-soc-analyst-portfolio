# TryHackMe: Introduction to SIEM

**Platform:** TryHackMe  
**Room:** Introduction to SIEM  
**Room URL:** https://tryhackme.com/room/introtosiem  
**Completed:** 30 November 2026  
**Focus:** SIEM fundamentals, log sources, log ingestion, detection rules, and alert investigation

## Objectives
- Understand why organizations centralize logs in a SIEM.
- Learn the difference between host-centric and network-centric logs.
- Understand log parsing, normalization, and correlation.
- Identify common log sources and ingestion methods.
- Understand how detection rules trigger alerts.
- Practice investigating alerts and deciding whether they are true or false positives.

## Key Concepts Learned

### SIEM
Security Information and Event Management (SIEM) platforms centralize logs from multiple sources, normalize and correlate events, apply detection rules, and provide alerts and dashboards for analysts.

### SIEM Capabilities
- Centralized log collection
- Parsing and normalization
- Event correlation
- Detection rules and real-time alerting
- Dashboards and reporting
- Search and investigation

### Log Sources Reviewed
- **Windows:** Event Viewer and Windows Event IDs
- **Linux:** Authentication, cron, kernel, and web-server logs
- **Web servers:** HTTP requests, responses, status codes, client IPs, and requested paths

### Log Ingestion Methods
1. Agent / Forwarder
2. Syslog
3. Manual upload
4. Listening-port forwarding

### Detection Rules
Detection rules use conditions on fields and values to trigger alerts. Examples studied included repeated failed logins, log-clearing events, and process-creation activity.

### Alert Investigation Workflow
1. Review the alert and its triggering rule.
2. Examine the associated event and relevant fields.
3. Check timestamp, hostname, username, process, and context.
4. Determine whether the activity is a true positive or false positive.
5. Document findings and follow escalation and response procedures.

## Hands-on Lab: Suspicious Process Alert

**Scenario:** The lab generated a suspicious activity alert. I examined the associated process-creation event and compared the process name with the detection rule.

| Field | Finding |
|---|---|
| Event ID | 4688 (Process Creation) |
| Hostname | HR_02 |
| Username | Chris |
| Process | `cudominer.exe` |
| Process Path | `C:\Users\Chris\temp\cudominer.exe` |
| Rule-Matched Term | `miner` |
| Assessment | True Positive in the lab scenario |

**Investigation Summary:** The process-creation event showed `cudominer.exe` running under the user Chris on host HR_02. The detection rule matched the term `miner` in the suspicious process name. Based on the lab context, I classified the event as a true positive.

> This is a simulated training environment. A process name alone is not proof of malicious activity in a real environment. Analysts should validate surrounding context and follow incident-response procedures.

## Takeaways
- A single event may not tell the full story; context and correlation matter.
- SIEM alerts are leads that require investigation, not automatic proof of an incident.
- Field-value pairs help analysts search and validate events.
- Understanding log sources and ingestion helps troubleshoot missing telemetry.
- Detection rules should be reviewed and tuned carefully to reduce false positives without losing useful detection coverage.

## Skills Practiced
- SIEM fundamentals
- Log-source identification
- Event ID interpretation
- Detection-rule reasoning
- Alert triage
- Process-event investigation
- True-positive / false-positive classification
- Investigation documentation

## Completion
Completed the TryHackMe **Introduction to SIEM** room and its simulated alert-investigation lab.

*Note: Room flags and answer keys are intentionally not included in this public portfolio write-up.*
