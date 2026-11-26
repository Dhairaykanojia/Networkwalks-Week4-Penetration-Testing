# Week 4 – Penetration Testing & Vulnerability Assessment

## Mediroza General Hospital | NETWORKWALKS

A cybersecurity assessment and documentation project completed as part of the **NETWORKWALKS Cybersecurity Internship – Batch B084**. This project covers reconnaissance, web application observations, portal review, PDF security concepts, evidence management, and professional penetration-testing reporting in a controlled training environment.

> **Status: In Progress.** This repository records observations supported by available evidence. It does not claim that every project milestone or vulnerability has been conclusively verified.

---

## Project Overview

| Detail | Information |
|---|---|
| Project | Mediroza General Hospital |
| Organization | NETWORKWALKS |
| Student | Dhairay Kanojiia |
| Batch | B084 |
| Week | Week 4 |
| Assessment Type | Black-box Penetration Testing & Vulnerability Assessment |
| Target | `https://medirozahospital.com` |
| Duration | 5 days (training brief) |
| Status | In Progress |

## Objectives

- Collect publicly available domain and DNS information.
- Review HTTP response information and website technology observations.
- Inspect publicly visible website and portal interfaces.
- Understand authentication, access-control, and data-protection concepts.
- Study PDF encryption using instructor-provided or approved training material.
- Maintain an evidence register and document observations carefully.
- Prepare a professional assessment report with recommendations.

## Scope and Rules

The training brief specifies the target domain and describes a black-box assessment in an authorized, controlled environment. Testing must remain within the approved scope and rules.

- Target scope: the specified training target only.
- No social engineering.
- No denial-of-service activity.
- No testing outside the approved scope.
- Do not publish patient, employee, credential, token, or other sensitive information.
- Do not treat an unverified observation as a confirmed vulnerability.

## Tools and Environment

- Kali Linux
- WHOIS
- Nslookup
- cURL
- WhatWeb
- Web browser
- Screenshot-based evidence and notes

## Milestones and Progress

### M1 – Initial Access & Reconnaissance

**Activities documented**
- WHOIS/domain information review
- DNS lookup
- HTTP response/header inspection
- `robots.txt` review
- Website technology observation
- Manual review of publicly visible website and portal interfaces

**Evidence-based observations**
- DNS information was collected.
- HTTP response/header information was captured.
- A WhatWeb observation returned HTTP 403.
- LiteSpeed was identified in collected response information.
- The public website and Patient Portal interface were screenshot-documented.
- A Patient Portal login interface displays username and password fields.
- A separate Staff Login link/interface is visible in the website evidence.

**Status:** Reconnaissance evidence collected. The full initial-access deliverable is not marked complete because the available evidence does not conclusively verify all required access outcomes.

### M2 – Data Extraction & PDF Security

**Activities documented**
- Review of portal listing evidence showing three pathology-report PDF entries.
- Study of PDF password protection and encryption concepts using training evidence.
- Documentation of evidence and verification limitations.

**Status:** Partial evidence reviewed. The available screenshots do not establish a complete, independently verified acquisition record for all required files.

### M3 – Data Exposure Assessment

**Activities planned/documented**
- Review sanitized training evidence and file properties.
- Understand risks of exposed backups and sensitive information.
- Record only verified observations.
- Keep sensitive content out of the public repository.

**Status:** Pending further verification and documentation. No confirmed exposure finding is claimed in this README.

### M4 – Final Penetration Testing Report

The report structure includes:
- Executive Summary
- Scope and Methodology
- Findings and Evidence
- Risk Rating
- Recommendations and Remediation
- Evidence Register
- Limitations and Disclaimer

**Status:** Draft prepared; assessment remains in progress.

## Security Observations (Preliminary)

These are observations from the available evidence, not confirmed vulnerability findings:

| Observation | Evidence | Status |
|---|---|---|
| DNS information collected | Terminal screenshot | Observed |
| HTTP response/header information collected | cURL screenshot | Observed |
| WhatWeb returned HTTP 403 | Terminal screenshot | Observed |
| LiteSpeed technology identified | Response evidence | Observed |
| Patient Portal login interface visible | Browser screenshot | Observed |
| Portal listing shows three encrypted PDF entries | Browser screenshot | Observed |
| PDF encryption/hash-analysis training screenshots exist | Training screenshots | Evidence reviewed; details not reproduced |

A 403 response or technology identification alone does not establish a vulnerability. Findings require validation, impact assessment, and evidence.

## Evidence Management

Suggested structure:

```text
Networkwalks-Week4/
├── README.md
├── M1_Reconnaissance/
│   └── Evidence/
├── M2_PDF_Security/
│   └── Evidence/
├── M3_Data_Exposure/
│   └── Evidence/
├── M4_Final_Report/
│   └── Penetration_Test_Report.md
└── Raw_Notes/
    └── Evidence_Register.md
```

Screenshots should be labeled consistently, reviewed for sensitive information, and sanitized before public upload.

## General Security Recommendations

- Enforce strong authentication and secure session handling.
- Apply server-side access controls to portal and document resources.
- Restrict sensitive documents to authorized users.
- Store backups securely and prevent public exposure.
- Use secure encryption and key-management practices.
- Monitor authentication and application activity.
- Review server configuration and unnecessary public information.
- Maintain logging, incident response, and regular security reviews.

## Learning Outcomes

- Reconnaissance and domain-information collection
- DNS and HTTP observation
- Website and portal interface review
- Authentication and access-control concepts
- PDF encryption and data-protection concepts
- Evidence organization and verification
- Security reporting and remediation writing

## Acknowledgement

Thanks to **NETWORKWALKS** and **Waqas Karim (CCIE)** for the learning opportunity and guidance through the cybersecurity internship.

## Disclaimer

This repository is for educational and authorized assessment documentation. All activities must remain within the written scope and rules of the training engagement. Sensitive information must not be disclosed. Only evidence-backed observations are presented; unverified outcomes are explicitly labeled.


DHAIRAY KANOJIIA

