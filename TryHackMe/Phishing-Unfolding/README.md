# TryHackMe SOC Simulator: Phishing Unfolding

## Project Overview
This project documents my investigation of the "Phishing Unfolding" scenario in the TryHackMe SOC Simulator.

**Platform:** TryHackMe SOC Simulator  
**Scenario:** Phishing Unfolding  
**Role:** SOC Analyst (Simulation)  
**Focus:** Alert triage, incident investigation, evidence correlation and escalation.

## Investigation Summary

During the investigation, I reviewed multiple security alerts and correlated events involving the same Windows host.

### Key Findings

1. **PowerView Script Creation**
   - A PowerView.ps1 file was created in the user's Downloads directory.
   - This activity required further investigation because PowerView can be used for Active Directory discovery.

2. **Network Drive Mapping**
   - A network drive was mapped to a financial records share.
   - This was investigated alongside the PowerView activity.

3. **Robocopy Activity**
   - Robocopy was launched from the mapped drive.
   - Its command referenced a destination folder named `exfiltration`.
   - Successful file copying was not independently confirmed.

4. **Suspicious DNS Queries**
   - Multiple unusual DNS queries were observed to the same suspicious domain.
   - Several query strings appeared encoded.
   - These events raised concern about possible DNS-based data exfiltration.

5. **Network Drive Disconnection**
   - The mapped network drive was later disconnected.
   - This was considered in the overall event timeline.

## SOC Analyst Skills Practiced

- Security alert triage
- True Positive and False Positive assessment
- Sysmon Event ID 1 and Event ID 11 analysis
- Process and parent-process investigation
- Suspicious DNS activity analysis
- Incident timeline development
- 5W incident documentation
- L2 escalation decisions
- Evidence correlation

## Incident Assessment

The correlated events were consistent with possible unauthorized discovery, data collection and DNS-based exfiltration.

However, the available process and DNS events alone did not independently confirm successful data transfer.

## Learning Outcome

This simulation helped me practice investigating individual alerts as part of a larger incident rather than treating every alert separately.

## Lab Reference

[TryHackMe SOC Simulator Public Summary](https://tryhackme.com/soc-sim/public-summary/4341dc50e2415b953b73922aba2eb962bf6dd48bfa32fe2efe5fe1c1f3cf3b3c958916ff0086aa68832346622ceffa82)

---

*Educational lab documentation. All investigations were performed in a simulated environment.*
