# TryHackMe: Pyramid of Pain - Domain Names

**Category:** SOC Analyst | Threat Intelligence | Incident Investigation  
**Platform:** TryHackMe  
**Investigation Tool:** ANY.RUN Sandbox  
**Topic:** Domain Names  
**Status:** Completed

---

## 1. Objective

The objective of this exercise was to understand how attackers use malicious domain names, URL shorteners, and Punycode techniques to hide malicious infrastructure and deceive users.

The exercise also introduced network investigation through ANY.RUN Sandbox.

## 2. Domain Names

A domain name is a human-readable address mapped to an IP address.

Examples:
- evilcorp.com
- tryhackme.evilcorp.com

Domain names can be used by attackers to host phishing websites and Command and Control (C2) infrastructure.

## 3. Punycode Attacks

Punycode allows Unicode characters to be represented using ASCII-compatible encoding.

Attackers can abuse visually similar characters to create deceptive domain names that resemble legitimate websites.

Example:

- Deceptive appearance: adịdas.de
- Punycode representation: xn--addas-o4a.de

**SOC Analyst Responsibilities:**
- Identify suspicious domain names.
- Investigate visually deceptive domains.
- Review DNS and proxy logs.
- Identify possible phishing activity.

## 4. URL Shorteners

URL shorteners convert long URLs into shorter links that redirect users to another destination.

Examples:
- bit.ly
- tinyurl.com
- ow.ly
- s.id
- x.co

Attackers may abuse these services to conceal malicious destinations.

SOC analysts should investigate shortened URLs before treating them as legitimate.

## 5. ANY.RUN Sandbox Investigation

ANY.RUN provides a sandbox environment for analyzing suspicious files and observing their behavior.

The Networking tab provides three important investigation areas.

### HTTP Requests
Used to investigate HTTP communication and identify suspicious web requests, downloaded resources, and possible callbacks.

### Connections
Used to observe communication between processes and external hosts.

### DNS Requests
Used to identify domains contacted by a suspicious sample and investigate potentially malicious DNS activity.

## 6. Indicators of Compromise (IoCs)

Important indicators covered in this exercise:

- Suspicious domain names
- Punycode domains
- Suspicious shortened URLs
- Unusual DNS requests
- Unexpected HTTP requests
- Suspicious external connections

## 7. Tools and Technologies

- ANY.RUN Sandbox
- DNS Monitoring
- Proxy Logs
- HTTP Request Analysis
- Threat Intelligence
- Domain Investigation

## 8. SOC Analyst Skills Developed

Through this exercise, I developed an understanding of:

1. Domain-based threat detection.
2. Punycode and domain spoofing.
3. URL shortener investigation.
4. DNS request analysis.
5. HTTP traffic investigation.
6. Network connection monitoring.
7. Identifying potential C2 infrastructure.

## 9. Conclusion

This exercise demonstrated how malicious domain names can be used to deceive users, hide malicious destinations, and support Command and Control infrastructure.

I learned how SOC analysts can use DNS requests, HTTP logs, proxy logs, and sandbox network activity to investigate suspicious domains and identify potential threats.

**Learning Outcome:** Improved understanding of domain-based threat intelligence and network investigation as part of SOC operations.

---

**Portfolio:** SOC Analyst Hands-on Investigation Portfolio  
**Learning Platform:** TryHackMe  
**Status:** Completed
