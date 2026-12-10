# Unified Kill Chain (UKC) Analysis

## Overview
The Unified Kill Chain (UKC) is a cybersecurity framework used to understand the different stages of a cyberattack. It helps security analysts identify attacker behaviour, understand attack progression, and improve defensive capabilities.

## 1. IN – Initial Access
The attacker attempts to gain an initial foothold in the target environment.

Key phases:
- Reconnaissance
- Weaponization
- Social Engineering
- Exploitation
- Persistence
- Defence Evasion
- Command and Control
- Pivoting

## 2. THROUGH – Internal Network Movement
After gaining initial access, the attacker attempts to explore the internal network, gain additional privileges, and access other systems.

Key phases:
- Pivoting
- Discovery
- UKC-Scenario-1.png
UKC-Scenario-2.png
- Privilege Escalation
- Execution
- Credential Access
- Lateral Movement

## 3. OUT – Final Objectives
The attacker attempts to achieve their strategic objectives by accessing valuable information or affecting business operations.

Key phases:
- Collection
- Exfiltration
- Impact
- Objectives

## 4. MITRE ATT&CK: Tactics vs Techniques

**Tactics:** Explain WHY an attacker performs an action and what they want to achieve.

**Techniques:** Explain HOW an attacker attempts to achieve that objective.

**Sub-techniques:** Provide more specific details about a technique.

Examples:
- Reconnaissance: TA0043
- Discovery: TA0007
- Credential Access: TA0006
- Exfiltration: TA0010
- Impact: TA0040

## 5. Practical Lab – Unified Kill Chain Scenario

### Scenario 1: Information Gathering
**Question:** The attacker uses tools to gather information about a system.

**Correct Answer:** Reconnaissance

**Explanation:** The attacker collects information about the target environment to identify potential opportunities.

### Scenario 2: Database Theft
**Question:** The attacker steals a database and sells it to a third party.

**Correct Answer:** Action and Objectives

**Explanation:** The attacker has achieved a strategic objective by compromising valuable company information.

## 6. CIA Triad Connection

- Confidentiality: Protecting sensitive information from unauthorized access.
- Integrity: Maintaining the accuracy and reliability of data.
- Availability: Ensuring systems and information remain accessible.

## 7. SOC Analyst Perspective

A SOC Analyst can use the Unified Kill Chain to:
- Identify suspicious activities.
- Investigate security alerts.
- Monitor unusual authentication events.
- Detect suspicious network traffic.
- Identify potential data exfiltration.
- Investigate unauthorized privilege changes.
- Improve incident response and defensive monitoring.

## 8. Lab Results

**Platform:** TryHackMe

**Room Topic:** Unified Kill Chain

**Status:** Completed

**Practical Exercise:** Unified Kill Chain Scenario

**Flag:** `THM{UKC_SCENARIO}`

## Conclusion

Understanding the Unified Kill Chain helps SOC Analysts understand how attacks progress from initial access to their final objectives. Combining UKC knowledge with MITRE ATT&CK, SIEM monitoring, and incident response skills provides a strong foundation for cybersecurity operations and Cloud Security.
