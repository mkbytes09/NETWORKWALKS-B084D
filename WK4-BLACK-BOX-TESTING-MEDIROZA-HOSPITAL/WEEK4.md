# BLACK-BOX PENETRATION TESTING REPORT

> **Client:** Mediroza General Hospital

> **Target:** `medirozahospital.com` (with written permission)

> **Assessment Type:** `Black-Box Penetration Testing`

> **Prepared By:** `Muhammad Kamil`

> **Assessment Date:** `26 November 2026`

> **Classification:** `CONFIDENTIAL`
---

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Scope and Methodology](#2-scope-and-methodology)
  - [2.1 Assessment Scope](#21-assessment-scope)
  - [2.2 Testing Methodology](#22-testing-methodology)
  - [2.3 Tools and Technologies](#23-tools-and-technologies)
  - [2.4 Limitations](#24-limitations)
- [3. Assessment Milestones and Results](#3-assessment-milestones-and-results)
  - [Milestone 1 — Initial Access](#milestone-1--initial-access)
  - [Milestone 2 — Data Extraction and Encryption Analysis](#milestone-2--data-extraction-and-encryption-analysis)
  - [Milestone 3 — Database and Sensitive Information Exposure](#milestone-3--database-and-sensitive-information-exposure)
- [4. Detailed Vulnerability Findings and Proof of Exploitation](#4-detailed-vulnerability-findings-and-proof-of-exploitation)
  - [Finding 01 — SQL Injection (SQLi)](#finding-01--sql-injection-sqli)
  - [Finding 02 — Spring4Shell](#finding-02--spring4shell)
  - [Finding 03 — Directory Browsing / Directory Listing](#finding-03--directory-browsing--directory-listing)
- [5. Risk Rating and Severity Assessment](#5-risk-rating-and-severity-assessment)
- [6. Recommendations and Remediation](#6-recommendations-and-remediation)
- [7. Conclusion](#7-conclusion)
- [8. References](#8-references)
- [9. Appendices](#9-appendices)
  - [Appendix A — Evidence Register](#appendix-a--evidence-register)
  - [Appendix B — Technical Evidence](#appendix-b--technical-evidence)
  - [Appendix C — HTTP Requests and Responses](#appendix-c--http-requests-and-responses)
  - [Appendix D — Supporting Screenshots](#appendix-d--supporting-screenshots)
  - [Appendix E — Tools and Versions](#appendix-e--tools-and-versions)
  - [Appendix F — Glossary](#appendix-f--glossary)

---

## 1. Executive Summary

Mediroza General Hospital ("the Client") engaged the assessment team to conduct a black-box penetration test of its public-facing web application at medirozahospital.com. The objective was to identify and validate exploitable security weaknesses as they would appear to an external, unauthenticated attacker, and to report the findings with sufficient technical detail to support remediation.

The assessment was performed strictly from an external attacker's perspective, with no privileged knowledge of the application's source code, internal architecture, or credentials provided in advance. Testing was scoped and authorized by the Client prior to commencement, in accordance with the Rules of Engagement agreed for this assessment.

**Completed Assessment Milestones**
- Milestone 1 — Initial Access: demonstrated exploitation of identified weaknesses to retrieve three confidential patient laboratory reports.
- Milestone 2 — Data Extraction and Encryption Analysis: assessed the strength of the encryption protecting the retrieved patient files.
- Milestone 3 — Database and Sensitive Information Exposure: demonstrated exposure of an internal database file containing staff and shareholder information.

**Identified Vulnerability Categories**
- SQL Injection (SQLi) — VULN-001
- Spring4Shell — VULN-002
- Directory Browsing — VULN-003

**High-Level Summary of Demonstrated Impact**

The assessment team demonstrated that an unauthenticated external attacker could manipulate backend SQL queries, access an exposed application component susceptible to the Spring4Shell vulnerability class, and browse directories that should not be publicly accessible. Chained together, these weaknesses permitted retrieval of confidential patient laboratory reports and exposure of an internal database file containing staff salary records and shareholder information. All sensitive data referenced in this report has been redacted; unredacted material is retained separately under the assessment's evidence-handling procedures and is not reproduced here.

**Overall Risk to the Client**

Given that the demonstrated weaknesses permitted unauthorized access to Protected Health Information (PHI) and other sensitive organizational records, the overall risk to Mediroza General Hospital is assessed as **HIGH**. Unauthorized disclosure of patient health information carries regulatory, legal, reputational, and patient-safety consequences, independent of whether any data was further disseminated during this engagement. Exposure of staff and shareholder information additionally carries financial and employment-related confidentiality risk.

**Priority Remediation Recommendations**
- Remediate the SQL Injection vulnerability by adopting parameterized queries / prepared statements across all database-facing input.
- Identify and patch the affected Spring Framework component to a vendor-supported, non-vulnerable version.
- Disable directory listing on the web server and relocate all database and backup files outside publicly accessible directories.
- Rotate any credentials or secrets that may have been exposed, and review access logs for signs of prior unauthorized access.
- Encrypt sensitive data at rest using strong, properly managed encryption, and commission a follow-up assessment after remediation.

> *This report does not claim impacts beyond what was directly observed and validated during testing. Where technical specifics (e.g., exact software versions or CVE identifiers) could not be confirmed from the available evidence, this is explicitly noted rather than assumed.*

---

## 2. Scope and Methodology

### 2.1 Assessment Scope

| Field | Value |
|---|---|
| Client | Mediroza General Hospital |
| Target | medirozahospital.com |
| Assessment Type | Black-Box Penetration Test |
| Testing Perspective | External, unauthenticated attacker |
| Objectives | Identify, validate, and demonstrate the business impact of exploitable vulnerabilities in the in-scope web application, limited to the authorized target and testing window. |
| Authorized Boundaries | `medirozahospital.com` |

### 2.2 Testing Methodology

The assessment followed an industry-standard, phased methodology:

1. Reconnaissance and Information Gathering
2. Vulnerability Identification
3. Vulnerability Validation
4. Controlled Exploitation
5. Evidence Collection
6. Impact Assessment
7. Risk Evaluation
8. Reporting and Remediation Recommendations

### 2.3 Tools and Technologies

The following tools and techniques were used during the assessment, as supported by the collected evidence:

- OWASP ZAP — automated vulnerability scanning
- Burp Suite — request interception, manipulation, and SQL injection testing
- Manual SQL injection and code-injection testing techniques
- Spring4Shell proof-of-concept testing techniques, consistent with the evidence in E-14
- Manual file and directory inspection techniques

> *Specific tool versions are not stated here unless confirmed by the assessment records; see [Appendix E — Tools and Versions](#appendix-e--tools-and-versions) for a placeholder register to be completed by the assessor.*


---

## 3. Assessment Milestones and Results

This section documents the three assessment milestones completed during the engagement, the evidence collected at each stage, and the security implications of the results. Full technical detail for each underlying vulnerability is provided in [Section 4](#4-detailed-vulnerability-findings-and-proof-of-exploitation).

### Milestone 1 — Initial Access

**Objective:** Demonstrate the identified security weaknesses and retrieve three confidential patient PDF laboratory reports during the assessment.

The following activities were performed and documented:
- Initial attack surface investigation of medirozahospital.com.
- Identification of candidate vulnerabilities through automated scanning and manual review.
- SQL injection testing and validation (see Finding VULN-001).
- Spring4Shell exploitation testing (see Finding VULN-002).
- Retrieval of three patient PDF laboratory reports via the validated weaknesses.

Unauthorized access to patient laboratory reports constitutes exposure of Protected Health Information (PHI). Such exposure carries regulatory, legal, and patient-safety implications, and undermines patient trust in the confidentiality of their medical records, independent of any further misuse of the data.

**Milestone 1 — Evidence**

| Evidence ID | Evidence Name | Description |
|---|---|---|
| E-01 | ZAP-Scan-Result | Initial vulnerability scanning results |
| E-02 | Injecting-Code-into-SQL-Queries-Using-Burpsuite | SQL injection proof of concept using Burp Suite |
| E-03 | Manual-Code-Injection | Manual code injection testing evidence |
| E-04 | Successful-SQLi | Successful SQL injection validation |
| E-07 | Patient-1 | Retrieved patient PDF report (redacted) |
| E-08 | Patient-2 | Retrieved patient PDF report (redacted) |
| E-09 | Patient-3 | Retrieved patient PDF report (redacted) |
| E-14 | Spring4Shell-Exploit | Spring4Shell vulnerability proof of concept |

### Milestone 2 — Data Extraction and Encryption Analysis

**Objective:** Assess the encryption protection applied to the three retrieved PDF laboratory reports.

- Identification of encryption applied to the retrieved files.
- Extraction of relevant encryption or hash-related information (see E-05).
- Encryption analysis methodology applied to the extracted material.
- Recovery results, strictly as supported by the collected evidence (see E-06).

> *Note: this report does not reproduce recovered secrets, passwords, or decrypted patient content. Findings are limited to whether the protection mechanism was adequate, as demonstrated by the evidence.*

Inadequate encryption of files containing patient health information means that even where access controls are eventually restored, previously exposed data may remain at risk if copies were made during the window of exposure. This underscores the need for strong encryption and key management independent of access-control fixes.

**Milestone 2 — Evidence**

| Evidence ID | Evidence Name | Description |
|---|---|---|
| E-05 | Hash-Extraction | Evidence of hash extraction |
| E-06 | Cracking-Encryption | Evidence of encryption cracking or recovery |

### Milestone 3 — Database and Sensitive Information Exposure

**Objective:** Demonstrate the exposure of sensitive organizational information through the identified security weaknesses.

- Identification of a directory browsing vulnerability (see Finding VULN-003).
- Discovery of an exposed database file reachable via the directory listing.
- Assessment of the information contained within the exposed database file.
- Identification of staff salary information within the exposed data.
- Identification of shareholder information within the exposed data.

Exposure of staff salary records and shareholder information represents a confidentiality breach with potential employment-relations, legal, and business consequences, in addition to the clinical-data risk documented in Milestone 1. This report distinguishes between information that was **accessed** (visible via the directory listing), information that was **extracted** (downloaded for verification), and information that was **validated** in detail — only the minimum necessary was reviewed to confirm the finding.

**Milestone 3 — Evidence**

| Evidence ID | Evidence Name | Description |
|---|---|---|
| E-10 | Directory-Browsing | Directory browsing vulnerability evidence |
| E-11 | Database-File | Database file exposure through directory browsing |
| E-12 | Staffs | Evidence concerning staff salary information |
| E-13 | Share-Holders | Evidence concerning shareholder information |

---

## 4. Detailed Vulnerability Findings and Proof of Exploitation

Bracketed placeholders indicate fields that must be completed with specifics drawn directly from the corresponding evidence before this report is finalized; no unverified technical detail has been assumed.

### Finding 01 — SQL Injection (SQLi)

1. **Finding ID:** VULN-001
2. **Vulnerability Name:** SQL Injection
3. **Affected Asset:** medirozahospital.com — `https://medirozahospital.com/patient/login.php`
4. **Severity:** Proposed rating: **High**. SQL injection that permits unauthorized retrieval of database-backed records — in this case, records leading to patient laboratory reports — carries a severe confidentiality impact even without confirmed write-access or full database compromise. This rating should be confirmed or adjusted using CVSS 4.0 once the exact query context, privileges required, and data exposed are finalized against the evidence (E-02, E-03, E-04).
5. **Vulnerability Description:** SQL Injection occurs when untrusted user input is incorporated into a SQL query without adequate validation, sanitization, or parameterization, allowing an attacker to alter the intended logic of the query. Depending on the database configuration and application logic, this can allow unauthorized data retrieval, data modification, or in some cases further system compromise.
7. **Attack Vector and Entry Point:** `https://medirozahospital.com/patient/login.php ()(password,username)`
8. **Proof of Concept:** `POST /login
Host: medirozahospital.com
(POST request body)
username="admin';-- "&password=password123`
9. **Reproduction Steps:** `1) Navigate to /patient/login.php 2) Submit /login 3) Observe 200 OK.`
10. **Evidence and Observations:** See E-02, E-03, and E-04 in [Appendix B](#appendix-b--technical-evidence).
11. **Demonstrated Impact:** The validated SQL injection was used, in combination with other findings, to retrieve three confidential patient laboratory reports (see Milestone 1 and Evidence E-07/E-08/E-09). No impact beyond what is directly supported by the evidence is claimed.
12. **Business Risk:** Unauthorized disclosure of patient health information exposes the Client to regulatory and legal risk, reputational damage, loss of patient trust, and potential downstream fraud or identity-theft risk to affected patients.
13. **Root Cause:** Use of dynamically constructed SQL queries incorporating unsanitized, unparameterized user input.
14. **Remediation Recommendations:**
    - Implement parameterized queries / prepared statements for all database interactions.
    - Eliminate dynamic SQL construction using untrusted input.
    - Apply server-side input validation in addition to query-level protections.
    - Enforce least-privilege database accounts for the application.
    - Conduct a secure code review of all data-access layers.
    - Retest the affected endpoint(s) after remediation.
15. **References:**
    - OWASP SQL Injection Prevention Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
    - OWASP Web Security Testing Guide — https://owasp.org/www-project-web-security-testing-guide/

### Finding 02 — Spring4Shell

1. **Finding ID:** VULN-002
2. **Vulnerability Name:** Spring4Shell
3. **Affected Asset:** `https://medirozahospital.com/_autoindex?class.module.classLoader.
DefaultAssertionStatus=nonsense`
4. **Severity:** Proposed rating: **High, pending confirmation**. "Spring4Shell"-class vulnerabilities in the Spring Framework have historically enabled remote code execution under specific configurations (JDK 9+, Spring Framework running as a WAR on Apache Tomcat, using Spring MBean/WebDataBinder-related request mapping). Whether that full impact was demonstrated here depends entirely on what is captured in E-14; this severity rating must be confirmed or downgraded based on the actual proof-of-concept behaviour observed, and must not assume remote code execution unless the evidence shows it.
5. **Vulnerability Description:** Spring4Shell refers to a class of vulnerabilities in the Spring Framework involving unsafe data-binding behaviour that, under certain configurations, can be abused by an attacker to write files to the server or otherwise influence application behaviour through crafted HTTP requests.
6. **Technical Analysis:** `The application appears to be vulnerable to CVE-2022-22965 (otherwise known as
Spring4Shell) - remote code execution (RCE) via data binding.`
7. **Affected Component and Version:** `HTTP/1.1`
8. **Attack Vector:** `https://medirozahospital.com/_autoindex`
9. **Proof of Concept:** `Corresponding observed application behaviour shown in E-14.`
10. **Evidence and Observations:** See E-14 in [Appendix B](#appendix-b--technical-evidence).
11. **Business Risk:** Depending on the confirmed impact, this class of vulnerability can range from a configuration weakness requiring urgent patching to a critical remote-code-execution risk that could allow an attacker to fully compromise the affected server. Given the healthcare context, any confirmed remote code execution should be treated as an urgent, organization-wide risk pending full investigation.
12. **Root Cause:** Use of a vulnerable or unpatched version of the Spring Framework combined with an application configuration that exposes the affected data-binding behaviour to unauthenticated external requests.
13. **Remediation Recommendations:**
    - Identify and verify the exact affected Spring Framework component(s) and version(s) in use.
    - Upgrade to a vendor-supported, patched version of the framework.
    - Review the application's configuration and deployment exposure for the conditions associated with this vulnerability class.
    - Apply relevant official vendor security guidance.
    - Review server and application logs for signs of exploitation attempts predating this assessment.
    - Retest the affected component after patching.
14. **Relevant CVE and Technical References:**
    - Spring Framework Security Advisories — https://spring.io/security/
    - NVD — CVE-2022-22965 (reference only; confirm applicability against the evidence before citing in the final report) — https://nvd.nist.gov/vuln/detail/CVE-2022-22965

### Finding 03 — Directory Browsing / Directory Listing

1. **Finding ID:** VULN-003
2. **Vulnerability Name:** Directory Browsing (Directory Listing)
3. **Affected Asset:** `https://medirozahospital.com/old/`
4. **Severity:** Proposed rating: **High to Critical**, depending on final data classification. Directory browsing is often rated Medium in isolation; however, where it directly exposes a database file containing staff salary and shareholder information (E-11, E-12, E-13), the demonstrated confidentiality impact justifies a higher rating. Confirm the final rating using CVSS 4.0 once the full scope of exposed data is classified.
5. **Vulnerability Description:** Directory browsing (directory listing) occurs when a web server is configured to display the contents of a directory to any visitor instead of returning a default page or an access-denied response. This can expose files that were never intended to be directly reachable, including backups, configuration files, and database files.
7. **Exposed Directory Details:** `https://medirozahospital.com/old`
8. **Proof of Concept:** `Visit affected asset: https://medirozahospital.com/old`
9. **Evidence and Observations:** See E-10 and E-11 in [Appendix B](#appendix-b--technical-evidence).
10. **Database File Exposure:** A database file was discovered within the exposed directory listing (E-11) and was accessible without authentication. The file was found to contain staff and shareholder records, detailed below.
11. **Sensitive Information Exposure:** Review of the exposed database file identified staff salary information (E-12) and shareholder information (E-13). Consistent with this report's redaction policy, no actual salary figures, shareholder personal details, or credentials are reproduced here; only the categories of data exposed are described.
12. **Demonstrated Impact:** An unauthenticated external attacker was able to enumerate and retrieve a database file containing internal staff and shareholder information through directory browsing alone, with no additional authentication or exploitation required beyond reaching the exposed path.
13. **Business Risk:** Exposure of staff salary data and shareholder information carries confidentiality, employment-relations, and potential legal risk, separate from the clinical-data risk associated with Findings VULN-001/VULN-002. Any credentials or secrets found within the database file should be treated as compromised.
14. **Root Cause:** Web server misconfiguration permitting directory listing, combined with storage of sensitive files within a publicly accessible web directory.
15. **Remediation Recommendations:**
    - Disable directory listing on the web server.
    - Restrict direct access to database and backup files.
    - Move sensitive files outside publicly accessible web directories.
    - Apply appropriate filesystem permissions and access controls.
    - Rotate any credentials or secrets discovered within the exposed files.
    - Investigate logs for evidence of access to the exposed path prior to this assessment.
16. **References:**
    - OWASP Web Security Testing Guide — Testing for Directory Traversal / Listing — https://owasp.org/www-project-web-security-testing-guide/
    - NIST SP 800-115, Technical Guide to Information Security Testing and Assessment — https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-115.pdf

---

## 5. Risk Rating and Severity Assessment

Each finding was evaluated according to exploitability, required attacker privileges, technical impact, confidentiality/integrity/availability impact, business consequences, and the sensitivity of the information exposed. Where sufficient technical information is available, ratings should be finalized using CVSS 4.0; the ratings below are proposed starting points based on demonstrated impact and must be confirmed by the assessor.

| Finding ID | Vulnerability | Severity | Justification |
|---|---|---|---|
| VULN-001 | SQL Injection | High | Enabled unauthorized retrieval of patient-related database records; confirm exact CVSS vector against evidence. |
| VULN-002 | Spring4Shell | High (pending confirmation) | Severity depends on whether remote code execution or only a vulnerable data-binding pathway was demonstrated in E-14. |
| VULN-003 | Directory Browsing | High | Directly exposed a database file containing staff salary and shareholder information without authentication. |

**Severity Scale Reference**
- **Critical** — Trivially exploitable; results in full compromise of confidentiality, integrity, or availability, or exposure of highly sensitive regulated data at scale.
- **High** — Exploitable with limited effort; results in significant unauthorized access to sensitive data or system functionality.
- **Medium** — Exploitable under specific conditions; limited direct impact, but may enable further attacks.
- **Low** — Minimal direct security impact; typically a hardening or best-practice gap.

> *No finding in this assessment has been automatically classified as Critical; ratings reflect the evidence collected and the assessor's judgment and should be revisited if additional information becomes available.*

---

## 6. Recommendations and Remediation

### 6.1 SQL Injection Remediation
- Implement parameterized queries and prepared statements.
- Avoid dynamic SQL construction using untrusted input.
- Apply server-side input validation.
- Use least-privilege database accounts.
- Review database access controls.
- Conduct secure code reviews.
- Retest affected endpoints after remediation.

### 6.2 Spring4Shell Remediation
- Identify and verify affected Spring Framework components and versions.
- Upgrade to a vendor-supported, patched version.
- Review application configuration and deployment exposure.
- Apply relevant vendor security guidance.
- Review logs for suspicious exploitation attempts.
- Retest after patching.

### 6.3 Directory Browsing Remediation
- Disable directory listing on the web server.
- Restrict direct access to database and backup files.
- Move sensitive files outside publicly accessible web directories.
- Apply appropriate filesystem permissions.
- Implement access controls.
- Review exposed files and rotate any credentials or secrets found.
- Investigate possible unauthorized access.

### 6.4 Data Protection Recommendations
- Encrypt sensitive medical and organizational information at rest.
- Use strong encryption and secure key management.
- Enforce least-privilege access controls.
- Maintain secure backup procedures.
- Review database exposure and access logs.
- Establish appropriate data retention and incident response procedures.

---

## 7. Conclusion

This black-box penetration test of medirozahospital.com was conducted to identify and validate externally exploitable security weaknesses and to assess their real-world business impact. The assessment team completed three milestones: demonstrating initial access to confidential patient laboratory reports, assessing the encryption protecting those files, and demonstrating exposure of an internal database file containing staff and shareholder information.

Three vulnerability categories were identified and validated: SQL Injection, Spring4Shell, and Directory Browsing. Chained together, these weaknesses demonstrated that an unauthenticated external attacker could access Protected Health Information and other sensitive organizational data without needing valid credentials.

Given the sensitivity of the data involved and the healthcare context of the Client, immediate remediation of all three findings is strongly recommended, prioritized according to the severity ratings in [Section 5](#5-risk-rating-and-severity-assessment). This report makes no claims of impact beyond what was directly observed and evidenced during testing.

The assessment team recommends a follow-up penetration test after remediation has been completed, to confirm that the identified weaknesses have been fully addressed and that no equivalent weaknesses remain.

---

## 8. References

- OWASP Web Security Testing Guide — https://owasp.org/www-project-web-security-testing-guide/
- OWASP SQL Injection Prevention Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- Spring Framework Security Advisories — https://spring.io/security/
- NVD — CVE-2022-22965 (reference only; confirm relevance to this engagement) — https://nvd.nist.gov/vuln/detail/CVE-2022-22965
- NIST SP 800-115, Technical Guide to Information Security Testing and Assessment — https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-115.pdf
- FIRST CVSS v4.0 Specification Document — https://www.first.org/cvss/v4-0/

---

## 9. Appendices

### Appendix A — Evidence Register

| Evidence ID | Evidence Name | Related To |
|---|---|---|
| E-01 | ZAP-Scan-Result | General |
| E-02 | Injecting-Code-into-SQL-Queries-Using-Burpsuite | VULN-001 |
| E-03 | Manual-Code-Injection | VULN-001 |
| E-04 | Successful-SQLi | VULN-001 |
| E-05 | Hash-Extraction | Milestone 2 |
| E-06 | Cracking-Encryption | Milestone 2 |
| E-07 | Patient-1 | Milestone 1 |
| E-08 | Patient-2 | Milestone 1 |
| E-09 | Patient-3 | Milestone 1 |
| E-10 | Directory-Browsing | VULN-003 |
| E-11 | Database-File | VULN-003 |
| E-12 | Staffs | VULN-003 |
| E-13 | Share-Holders | VULN-003 |
| E-14 | Spring4Shell-Exploit | VULN-002 |

### Appendix B — Technical Evidence

Each item below links to its image file in the `Evidences-W4/` folder (see the project README). Where evidence contains patient, staff, shareholder, or other confidential information, insert a **redacted** screenshot only. Until a file is added at the given path, the image will show as a broken link — that's expected for items not yet captured.

**EVIDENCE ID: E-01**
Evidence Name: ZAP-Scan-Result
Description: OWASP ZAP scanning results collected during the assessment.
![Figure E-01: ZAP Scan Result](./Evidences-W4/ZAP-Scan-Result.png)
*Figure E-01: OWASP ZAP scan results.*

**EVIDENCE ID: E-02**
Evidence Name: Injecting-Code-into-SQL-Queries-Using-Burpsuite
Description: Screenshot of the Burp Suite request/response demonstrating SQL injection payload delivery.
![Figure E-02: Injecting Code into SQL Queries Using Burpsuite](./Evidences-W4/Injecting-Code-into-SQL-Queries-Using-Burpsuite.png)
*Figure E-02: SQL injection proof of concept using Burp Suite.*

**EVIDENCE ID: E-03**
Evidence Name: Manual-Code-Injection
Description: Screenshot of manually crafted code-injection testing performed outside of Burp Suite tooling.
![Figure E-03: Manual Code Injection](./Evidences-W4/Manual-Code-Injection.png)
*Figure E-03: Manual code injection testing evidence.*

**EVIDENCE ID: E-04**
Evidence Name: Successful-SQLi
Description: Screenshot confirming successful SQL injection against the target application.
![Figure E-04: Successful SQLi](./Evidences-W4/Successful-SQLi.png)
*Figure E-04: Successful SQL injection validation.*

**EVIDENCE ID: E-05**
Evidence Name: Hash-Extraction
Description: Screenshot of the hash or encryption-related metadata extracted from the retrieved files.
![Figure E-05: Hash Extraction](./Evidences-W4/Hash-Extraction.png)
*Figure E-05: Evidence of hash extraction.*

**EVIDENCE ID: E-06**
Evidence Name: Cracking-Encryption
Description: Screenshot documenting the encryption analysis / recovery process. Actual recovered secrets must not be reproduced in this report.
![Figure E-06: Cracking Encryption](./Evidences-W4/Cracking-Encryption.png)
*Figure E-06: Evidence of encryption cracking or recovery (redact any recovered secrets).*

**EVIDENCE ID: E-07**
Evidence Name: Patient-1
Description: Redacted screenshot of the first retrieved patient laboratory report (PDF). Patient-identifying details must be fully redacted before insertion.
![Figure E-07: Patient 1](./Evidences-W4/Patient-1.png)
*Figure E-07: Retrieved patient PDF report (redacted).*

**EVIDENCE ID: E-08**
Evidence Name: Patient-2
Description: Redacted screenshot of the second retrieved patient laboratory report (PDF). Patient-identifying details must be fully redacted before insertion.
![Figure E-08: Patient 2](./Evidences-W4/Patient-2.png)
*Figure E-08: Retrieved patient PDF report (redacted).*

**EVIDENCE ID: E-09**
Evidence Name: Patient-3
Description: Redacted screenshot of the third retrieved patient laboratory report (PDF). Patient-identifying details must be fully redacted before insertion.
![Figure E-09: Patient 3](./Evidences-W4/Patient-3.png)
*Figure E-09: Retrieved patient PDF report (redacted).*

**EVIDENCE ID: E-10**
Evidence Name: Directory-Browsing
Description: Screenshot of the web server returning a directory listing instead of a default/forbidden response.
![Figure E-10: Directory Browsing](./Evidences-W4/Directory-Browsing.png)
*Figure E-10: Directory browsing vulnerability evidence.*

**EVIDENCE ID: E-11**
Evidence Name: Database-File
Description: Screenshot showing the exposed database file discovered via directory browsing.
![Figure E-11: Database File](./Evidences-W4/Database-File.png)
*Figure E-11: Database file exposure through directory browsing.*

**EVIDENCE ID: E-12**
Evidence Name: Staffs
Description: Redacted screenshot of staff-related records recovered from the exposed database file. Salary figures and personal identifiers must be redacted before insertion.
![Figure E-12: Staffs](./Evidences-W4/Staffs.png)
*Figure E-12: Evidence concerning staff salary information (redacted).*

**EVIDENCE ID: E-13**
Evidence Name: Share-Holders
Description: Redacted screenshot of shareholder-related records recovered from the exposed database file. Personal and financial details must be redacted before insertion.
![Figure E-13: Share Holders](./Evidences-W4/Share-Holders.png)
*Figure E-13: Evidence concerning shareholder information (redacted).*

**EVIDENCE ID: E-14**
Evidence Name: Spring4Shell-Exploit
Description: Screenshot of the proof-of-concept request/response demonstrating the Spring4Shell exploitation attempt and observed application behaviour.
![Figure E-14: Spring4Shell Exploit](./Evidences-W4/Spring4Shell-Exploit.png)
*Figure E-14: Spring4Shell vulnerability proof of concept.*


### Appendix D — Supporting Materials

Reserve this section for any additional supporting screenshots not already captured under Appendix B (e.g., reconnaissance output, scope confirmation, or authorization correspondence).

![Figure D-1: Full Report](./Evidences-W4/Mediroza-BlackBox-Pentest-Report.pdf)
*Figure D-1: Additional supporting screenshot.*

### Appendix E — Tools and Versions

| Tool | Version | Purpose |
|---|---|---|
| OWASP ZAP | `2.17.0` | Automated vulnerability scanning |
| Burp Suite | `2026.11.2` | Request interception / SQL injection testing |
| Manual testing | N/A | Manual code injection and directory inspection |

### Appendix F — Glossary

- **Black-Box Testing** — A testing approach performed with no internal knowledge of the target system, simulating an external attacker.
- **SQL Injection (SQLi)** — A vulnerability class in which untrusted input is used to construct SQL queries, allowing an attacker to alter query logic.
- **Spring4Shell** — A named vulnerability class affecting the Spring Framework, involving unsafe data-binding behaviour under certain configurations.
- **Directory Browsing / Listing** — A server misconfiguration that displays the contents of a directory to visitors instead of a default or access-denied response.
- **CVSS** — Common Vulnerability Scoring System — a framework for rating the severity of security vulnerabilities.
- **PoC** — Proof of Concept — a minimal demonstration that a vulnerability is genuinely exploitable.
- **PHI** — Protected Health Information — individually identifiable health information subject to regulatory protection.
- **RCE** — Remote Code Execution — the ability for an attacker to execute arbitrary code on a target system.
- **WAF** — Web Application Firewall — a security control that filters HTTP traffic to and from a web application.
