# TryHackMe: Introduction to EDRs

## Overview
Completed the TryHackMe Introduction to EDRs learning room, covering Endpoint Detection and Response (EDR) fundamentals, endpoint telemetry, threat detection, alert investigation, and response capabilities.

## Topics Covered

- EDR fundamentals and architecture
- EDR Agents and centralized EDR Console
- Endpoint telemetry collection
- Process execution and parent-child relationships
- Network connection monitoring
- Command-line activity monitoring
- File and registry activity
- Behavioral Detection
- Anomaly Detection
- IOC Matching
- MITRE ATT&CK Mapping
- Machine Learning-based detection
- Alert severity and investigation
- True Positive vs False Positive
- Endpoint Isolation
- Process Termination
- File Quarantine
- Remote Response
- Digital Forensics Artefact Collection
- EDR and SIEM integration

## EDR Architecture

**EDR Agent → Telemetry → EDR Console → Detection → Alert → Investigation → Response**

EDR agents collect endpoint activity and send telemetry to a centralized console. The console analyzes the collected information and identifies suspicious activities that may require investigation.

## Telemetry Investigated

- Process execution and termination
- Parent-child process relationships
- Network connections
- Command-line activity
- File modifications
- Registry modifications

## Detection Techniques

| Technique | Purpose |
|---|---|
| Behavioral Detection | Identifies suspicious behavior |
| Anomaly Detection | Detects deviations from normal activity |
| IOC Matching | Matches known threat indicators |
| MITRE ATT&CK | Maps activity to attacker tactics and techniques |
| Machine Learning | Identifies suspicious patterns across activities |

## Response Capabilities

- Host Isolation
- Process Termination
- File Quarantine
- Remote Investigation
- Artefact Collection

## SOC Analyst Workflow

1. Receive and acknowledge alert
2. Review severity and alert details
3. Investigate endpoint telemetry
4. Examine process, user, host and network activity
5. Determine True Positive or False Positive
6. Recommend or perform appropriate containment
7. Document investigation findings

## Key Learning

This room helped me understand how EDR solutions monitor endpoint activity, detect suspicious behaviors, provide investigation context, and support incident response.

I learned the importance of analyzing telemetry and process relationships instead of judging an activity using a single indicator.

## Training Platform

TryHackMe: Introduction to EDRs

https://tryhackme.com/room/introductiontoedrs

**Status:** Completed  
**Focus:** Endpoint Security | SOC Analysis | Threat Detection | Incident Response
