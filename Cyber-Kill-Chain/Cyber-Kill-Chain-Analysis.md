# Cyber Kill Chain Analysis

**Platform:** TryHackMe  
**Learning Path:** SOC Level 1  
**Room:** Cyber Kill Chain  
**Case Study:** Target Corporation Data Breach (2013)  
**Framework:** Lockheed Martin Cyber Kill Chain

## 1. Objective

The objective of this practical was to understand the Cyber Kill Chain framework and analyze attack techniques associated with the 2013 Target Corporation data breach.

## 2. Incident Background

Target Corporation disclosed a major payment card data breach in December 2013.

- Approximately 40 million payment card accounts were affected.
- The reported breach period was November 27 to December 15, 2013.
- Target later agreed to an $18.5 million multistate settlement.

## 3. Cyber Kill Chain Mapping

| Stage | Technique |
|---|---|
| Weaponization | PowerShell |
| Delivery | Spearphishing Attachment |
| Exploitation | Exploit Public-Facing Application |
| Installation | Dynamic Linker Hijacking |
| Command & Control | Fallback Channels |
| Actions on Objectives | Data from Local System |

Reconnaissance was not relevant to this particular practical.

## 4. Practical Tasks

1. Reviewed the Cyber Kill Chain stages.
2. Analyzed the six provided techniques.
3. Matched each technique with its relevant stage.
4. Arranged the techniques in the Static Site Lab.
5. Used Check Answers to validate the results.

## 5. Key Learning Outcomes

- Understanding the Cyber Kill Chain framework.
- Recognizing suspicious PowerShell activity.
- Understanding spearphishing as an attack delivery method.
- Identifying risks associated with public-facing applications.
- Understanding command and control communication.
- Recognizing potential data collection activities.

## 6. SOC Analyst Defensive Recommendations

- Monitor suspicious PowerShell execution.
- Use email filtering and attachment scanning.
- Patch internet-facing applications.
- Monitor suspicious library-loading behavior.
- Detect unusual outbound network connections.
- Monitor access to sensitive information.
- Use SIEM solutions for centralized security monitoring.

## 7. Conclusion

This practical strengthened my understanding of cyberattack stages and how the Cyber Kill Chain framework can support SOC investigations.

It also improved my knowledge of threat analysis, attack detection, and defensive security monitoring.

**Status:** Practical Completed

## 8. Evidence
## 8. Evidence

![Cyber Kill Chain Practical Evidence](Screenshot%202026-12-03%20221452.png)
See the accompanying screenshot in this folder.

## 9. References

- TryHackMe: https://tryhackme.com/
- Target Corporation: https://corporate.target.com/news-features/article/2013/12/important-notice-unauthorized-access-to-payment-ca
