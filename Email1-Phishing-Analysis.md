# Phishing Email Analysis Report

## 1. Case Information

| Field | Details |
|---|---|
| Investigation type | Email security / phishing analysis |
| Lab source | TryHackMe email investigation exercise |
| Evidence reviewed | `email1.eml` displayed in Mozilla Thunderbird |
| Analysis date | 13 December 2026 |
| Analyst | Security Operations Analyst (Lab Exercise) |
| Initial assessment | **Suspicious email; further validation required** |

## 2. Executive Summary

A suspicious email claiming to be from **ADT Security Services** was reviewed in Mozilla Thunderbird. The visible message headers show a sender address using the `ant.anki-tech.com` domain and a Reply-To address on the same domain. The email is addressed to a Yahoo mailbox and has a subject related to protecting a home and budget.

The screenshot also shows Thunderbird blocking remote content for privacy. The visible message contains a phone number, while much of the message body appears as unavailable or blocked content.

Based on the screenshot alone, the email should be treated as **suspicious and unverified**. The available evidence is not sufficient to conclusively label it as phishing or to identify the sender's true origin.

## 3. Email Header Observations

| Header / field | Observed value |
|---|---|
| Display name | ADT Security Services |
| From address | `newsletters@ant.anki-tech.com` |
| To address | `alexa@yahoo.com` |
| Reply-To | `reply@ant.anki-tech.com` |
| Subject | `Help protect your budget by protecting your home` |
| Date shown | `6/21/21, 15:35` |

## 4. Evidence and Observations

### Evidence 1: Thunderbird message view

The screenshot captured during the lab shows:

- The sender display name is **ADT Security Services**.
- The sender's email domain is `ant.anki-tech.com`.
- The Reply-To address also uses `ant.anki-tech.com`.
- Thunderbird displays a warning that remote content has been blocked.
- A phone number, `1-844-674-3380`, is visible in the message.
- Several message image areas appear unavailable in the captured view.

![Thunderbird screenshot showing the email headers and message content](evidence/email1-thunderbird-screenshot.png)

*Figure 1: Original Thunderbird evidence captured during the email investigation lab.*

## 5. Suspicious Indicators

1. **Sender identity requires verification:** The display name claims to represent ADT Security Services, but the visible sender address uses `ant.anki-tech.com`. The relationship between this domain and the claimed organization has not been verified.
2. **Reply-To requires review:** The Reply-To address uses the same non-verified domain. This should be checked against trusted, independently obtained contact information.
3. **Remote content is blocked:** Thunderbird blocked remote content. This is a privacy protection and is not, by itself, proof of phishing.
4. **Phone number in the message:** The visible phone number should not be trusted without independent verification. Do not call it based only on this email.

## 6. Indicators of Compromise (IOCs) and Artifacts

| Type | Value | Assessment |
|---|---|---|
| Sender domain | `ant.anki-tech.com` | Unverified; requires investigation |
| Sender address | `newsletters@ant.anki-tech.com` | Unverified sender |
| Reply-To address | `reply@ant.anki-tech.com` | Unverified reply destination |
| Phone number | `1-844-674-3380` | Message artifact; not independently verified |
| Recipient | `alexa@yahoo.com` | Email header artifact |

**Note:** These are observed artifacts, not confirmed malicious IOCs. No IP address, malicious URL, attachment hash, or decoded flag is established by the supplied screenshot.

## 7. Investigation Limitations

The supplied screenshot does not show the complete raw email source or full message body. Therefore, this report does not claim to have verified:

- The `X-Originating-IP` value.
- SPF, DKIM, or DMARC authentication results.
- The complete list of URLs or attachments.
- Any Base64-encoded content or hidden flag.
- Whether the phone number or sender domain is malicious.

These items require inspection of the original `email1.eml` file and its full message source.

## 8. Recommended Defensive Actions

- Do not reply to the email, open unexpected links, download attachments, or call the number shown in the message.
- Verify the claimed organization using contact details from its official website, reached independently.
- Review the full email headers and authentication results.
- Inspect URLs and attachments in an approved, isolated analysis environment.
- If this were received in a real organization, preserve the original email and escalate it to the security team for further investigation.

## 9. Analyst Verdict

**Verdict: SUSPICIOUS — FURTHER INVESTIGATION REQUIRED**

The sender identity and reply destination are not verified, and the visible message includes a phone number while remote content is blocked. These observations justify caution and further analysis, but the screenshot alone does not prove that the email is malicious.

## 10. Skills Demonstrated

- Email header identification.
- Sender and Reply-To comparison.
- Recognition of suspicious email artifacts.
- Evidence documentation.
- Preliminary phishing triage.
- Writing a cautious, evidence-based SOC assessment.

---

**Portfolio note:** This is a lab-based preliminary analysis using the supplied Thunderbird screenshot. Findings should be updated if the raw `.eml` source or additional evidence becomes available.
