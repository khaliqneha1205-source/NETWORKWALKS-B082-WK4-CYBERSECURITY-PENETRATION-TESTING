# NetworkWalks Internship – Week 4 Penetration Testing Project
## Target: Mediroza General Hospital (medirozahospital.com)

## 1. Overview

This repository documents a black-box web application penetration test performed against **Mediroza General Hospital**, a simulated healthcare web application provided as the Week 4 capstone exercise for the NetworkWalks Cybersecurity Internship Program. The engagement was carried out in a controlled training environment on a target explicitly assigned for this purpose.

**Disclaimer:** This assessment was conducted solely for educational purposes under the internship's authorized scope. All patient names, records, and credentials referenced below belong to a fictional training environment and do not represent real individuals or real healthcare data.

## 2. Objective

To identify security weaknesses in the Mediroza General Hospital web application — including information disclosure, access control issues, and weak protection of sensitive patient data — and document them following a standard penetration testing methodology.

## 3. Scope

- **Target:** `https://medirozahospital.com`
- **Type:** Black-box web application assessment
- **Areas tested:** Public site, patient portal, staff login, exposed directories/files
- **Out of scope:** Any destructive testing, denial-of-service, or real patient data

## 4. Tools Used

| Tool | Purpose |
|---|---|
| `curl` | Fetching `robots.txt`, `sitemap.xml`, and HTTP headers |
| `gobuster` | Directory and endpoint enumeration |
| Firefox DevTools | Inspecting the patient portal and login flow |
| `pikepdf` (Python) | Programmatic PDF password testing and decryption |
| `qpdf` | Checking PDF encryption parameters |
| SecLists wordlists | Password cracking against protected lab reports |

## 5. Methodology

The assessment followed a standard black-box web app testing flow:

1. **Reconnaissance** – passive information gathering (`robots.txt`, `sitemap.xml`)
2. **Enumeration** – directory/file discovery with `gobuster`
3. **Vulnerability Analysis** – reviewing exposed files and access controls
4. **Exploitation** – password cracking on protected PDF reports
5. **Reporting** – documenting findings, evidence, and remediation

## 6. Findings

### Finding 1 — Information Disclosure via `robots.txt`
**Severity:** Low
`robots.txt` explicitly lists sensitive paths not meant for public indexing:
```
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
```
This effectively hands an attacker a map of interesting directories to investigate first, including the `/old/` directory later found to expose a database backup.

**Recommendation:** Do not rely on `robots.txt` to hide sensitive paths — it is publicly readable by anyone. Restrict access via proper server-side authentication/authorization instead.

---

### Finding 2 — Directory Listing Enabled, Exposing a Database Backup
**Severity:** High
Browsing to `/old/` returns a full directory listing (rather than a 403/404), exposing:
```
mediroza_db_backup_2019.sql (7 KB)
```
A publicly downloadable SQL backup file is a critical exposure — it can contain table structures, stored credentials, patient records, or hashes depending on its contents.

**Recommendation:** Disable directory listing (`Options -Indexes` in Apache, equivalent in LiteSpeed/Nginx), and remove backup files from any web-accessible directory entirely.

---

### Finding 3 — Enumerable Patient Portal Structure
**Severity:** Informational
`gobuster` enumeration against `/patient/` revealed the `/patient/reports/` endpoint (HTTP 301 redirect), confirming the application structure hinted at by `robots.txt` and allowing further targeted testing of the reports feature.

```
gobuster dir -u https://medirozahospital.com/patient/ -w /usr/share/wordlists/dirb/common.txt -b 403,404
reports (Status: 301) [Size: 795] → https://medirozahospital.com/patient/reports/
```

---

### Finding 4 — Weak Passwords Protecting Confidential Patient Lab Reports
**Severity:** High
The patient portal allows downloading password-protected PDF pathology reports (`patient_report_1.pdf` – `patient_report_3.pdf`, corresponding to patients S. Dlamini, P. Reddy, and E. Thompson). While the reports are encrypted, the passwords protecting them were trivially weak and recovered using small, publicly available wordlists:

| Patient | File | Password Found |
|---|---|---|
| S. Dlamini / P. Reddy report | `patient_report_1.pdf` | `123456` |
| P. Reddy / S. Dlamini report | `patient_report_2.pdf` | `password` |
| E. Thompson report | `patient_report_3.pdf` | *(pending at time of writing)* |

Despite "encryption" being applied, using top-10-most-common passwords provides effectively no real protection of confidential medical data (lab results, diagnoses, referring doctor, date of birth).

**Recommendation:** Enforce strong, unique, randomly-generated passwords for any patient-specific protected document, ideally delivered via a secure out-of-band channel (e.g. one-time secure link) rather than a guessable or shared password scheme.

---

### Finding 5 — Corrupted/Malformed PDF Delivery *(optional, include if relevant to your writeup)*
**Severity:** Low
One or more delivered PDF files contained extraneous bytes prepended before the valid `%PDF` header, causing standard tools (`pdfinfo`, `qpdf`) to initially report the file as damaged. This does not appear to be a security control, but is worth noting as a data-integrity/delivery issue in the CMS's file-serving pipeline.

## 7. Evidence / Screenshots

All supporting screenshots are stored in the `/screenshots` folder of this repository and referenced below:

```
screenshots/
├── 01-robots-sitemap-recon.png
├── 02-pathology-report-reddy.png
├── 03-pathology-report-dlamini.png
├── 04-password-cracking-wordlist.png
├── 05-patient-portal-reports-list.png
├── 06-directory-listing-old-backup.png
├── 07-gobuster-enumeration.png
└── 08-patient-portal-login.png
```

Example embed:
```markdown
![robots.txt and sitemap.xml recon](screenshots/01-robots-sitemap-recon.png)
```

## 8. Summary & Recommendations

| # | Finding | Severity |
|---|---|---|
| 1 | Information disclosure via `robots.txt` | Low |
| 2 | Directory listing exposing DB backup | High |
| 3 | Enumerable patient portal structure | Informational |
| 4 | Weak passwords on confidential PDFs | High |
| 5 | Malformed PDF delivery | Low |

Overall, Mediroza General Hospital's web application exposes multiple avenues for an attacker to reach and read confidential patient data with minimal effort — none of the issues above required advanced exploitation, only basic reconnaissance and common-password cracking. Addressing directory listing and enforcing strong document passwords should be prioritized first.

## 9. Author

- Internship Program: NetworkWalks Academy
- Week: 4 (Capstone Penetration Testing Project)
- Author: *(your name)*
- Date: *(assessment date)*
