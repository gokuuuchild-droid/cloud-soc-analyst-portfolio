# TryHackMe: Cyber Kill Chain Analysis

**Platform:** TryHackMe  
**Learning Path:** SOC Level 1  
**Room:** Cyber Kill Chain  
**Case Study:** Target Corporation Data Breach (2013)  
**Category:** Blue Team / Threat Analysis  
**Framework:** Lockheed Martin Cyber Kill Chain

---

## 1. Project Overview

This practical exercise focuses on analyzing the 2013 Target Corporation cyberattack using the Cyber Kill Chain framework.

The objective was to understand how different attack techniques fit into the stages of a cyberattack and how security analysts can use this framework to understand and investigate security incidents.

## 2. Incident Background

Target Corporation publicly confirmed a major payment card data breach on December 19, 2013.

Key incident details:

- Approximately 40 million credit and debit card accounts were affected.
- The reported period was November 27 to December 15, 2013.
- Target later agreed to an $18.5 million multistate settlement.

## 3. Cyber Kill Chain Analysis

The practical required six relevant stages of the Cyber Kill Chain.

| Stage | Technique | Analysis |
|---|---|---|
| Weaponization | PowerShell | Scripting technology associated with preparing and executing malicious activity. |
| Delivery | Spearphishing Attachment | A malicious attachment is used as a delivery method. |
| Exploitation | Exploit Public-Facing Application | Exploiting a vulnerability in an internet-facing application. |
| Installation | Dynamic Linker Hijacking | Manipulating the library-loading process to establish persistence. |
| Command & Control | Fallback Channels | Alternative communication channels used to maintain communication. |
| Actions on Objectives | Data from Local System | Collecting data from a compromised system. |

**Reconnaissance:** Not included in this particular exercise.

## 4. Practical Implementation

The practical was completed using the TryHackMe Static Site Lab.

Tasks performed:

1. Reviewed the Cyber Kill Chain framework.
2. Examined all six provided techniques.
3. Matched each technique to its corresponding attack stage.
4. Arranged the stages in the correct sequence.
5. Used the Check Answers feature to validate the placement.

## 5. Key Learning Outcomes

Through this practical, I learned:

- How the Cyber Kill Chain framework represents attack progression.
- How PowerShell relates to the Weaponization stage in this exercise.
- How spearphishing attachments can be used for initial delivery.
- Why public-facing applications require security monitoring.
- How persistence and alternative communication channels fit into attack analysis.
- Why monitoring sensitive data access and potential data collection is important.

## 6. Blue Team Defensive Recommendations

From a SOC analyst perspective, organizations should:

- Monitor suspicious PowerShell activity.
- Implement email security and attachment scanning.
- Regularly patch internet-facing applications.
- Monitor unusual application and library-loading behavior.
- Detect suspicious outbound network communication.
- Monitor sensitive file access and unusual data transfers.
- Maintain centralized security logs through a SIEM platform.

## 7. Conclusion

This practical improved my understanding of the Cyber Kill Chain framework and its application to real-world security incidents.

Understanding the different stages helps SOC analysts recognize suspicious activity, investigate potential threats, and recommend appropriate defensive controls.

**Project Status:** Practical analysis completed.

## 8. Evidence

The following screenshot shows the Cyber Kill Chain practical interface.

![Cyber Kill Chain Practical Evidence](cyber-kill-chain-evidence.webp)

## 9. References

- TryHackMe: https://tryhackme.com/room/cyberkillchainzmt
- Cyber Kill Chain Practical Walkthrough: https://www.jalblas.com/blog/tryhackme-cyber-kill-chain-walkthrough-soc-level-1/
- Target Corporation: https://corporate.target.com/news-features/article/2013/12/important-notice-unauthorized-access-to-payment-ca

---

**Portfolio:** SOC Analyst Portfolio  
**Focus:** Security Operations, Threat Analysis, Incident Investigation and Blue Team Defence
