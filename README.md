# NETWORKWALKS-B084-WK4-BLACK-BOX-PENETRATION-TEST
Authorized black-box pentest uncovering SQL injection, weak PDF encryption, and an exposed backup directory leaking fake hospital staff/shareholder data.

## Mediroza General Hospital — Black-Box Penetration Test
**Networkwalks Cybersecurity Internship — Batch B083 | Week 4**

> ⚠️ **Disclaimer:** This engagement was performed only against a system for which written authorisation was explicitly granted as part of a controlled training exercise. All techniques, tools, and findings documented here are for educational purposes only. Do not use any of this against a system you do not own or have explicit written permission to test. Unauthorised access is illegal in most countries, even when no damage is caused.

---

## 📋 Project Overview

| | |
|---|---|
| **Client** | Mediroza General Hospital |
| **Target** | `https://medirozahospital.com` |
| **Engagement Type** | Black-box Penetration Test |
| **Duration** | 5 Days |
| **Authorisation** | Written permission granted by client |

**Scope:** Full black-box penetration test — identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report.

**Rules of Engagement:** Testing limited to the target domain only. No social engineering. No denial-of-service testing. No testing outside the agreed scope.

---

## 🎯 Milestones

This assignment was broken into four milestones (M1–M4). Below is what each required and exactly how it was achieved.

### M1 — Initial Access
**Goal:** Attack the website and retrieve 3 confidential patient PDF lab reports.

**How it was done:**
1. Performed reconnaissance on the target (WHOIS, DNS, Nmap service scan) to understand the hosting environment.
2. Identified the patient portal login form as the main exposed entry point.
3. Tested the authentication mechanism for input-handling weaknesses.
4. Found that the login form was vulnerable to **SQL injection** — submitting `admin'--` as the username (with any password) commented out the rest of the backend SQL query, bypassing authentication entirely.
5. Used the resulting unauthorised access to retrieve three password-protected PDF patient lab reports (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`).

**Result:** ✅ Authentication bypass achieved via SQL injection; all 3 PDFs retrieved.

---

### M2 — Data Extraction
**Goal:** Crack the encryption on all 3 retrieved files.

**How it was done:**
Each PDF was protected with Standard V2.3 128-bit encryption, but with a different password strength — so a different cracking approach was needed for each:

| File | Password | Method / Tool | Time Taken |
|---|---|---|---|
| `patient_report_1.pdf` | `123456` | John the Ripper (JTR) | Seconds |
| `patient_report_2.pdf` | `password` | Networkwalks-provided cracking tool | Seconds |
| `patient_report_3.pdf` | `!@#$%^&` | Networkwalks tool + `rockyou.txt` dictionary attack | ~1 hour |

Steps used for each file:
1. Confirmed encryption status with `exiftool`.
2. Attempted quick/common-password cracking first (JTR, provided tool).
3. When the first two methods failed on the third file, escalated to a full dictionary attack using the `rockyou.txt` wordlist.
4. Decrypted each file with `qpdf --password=<cracked_password> --decrypt` and extracted readable content with `pdftotext` / `exiftool`.

**Result:** ✅ All 3 PDFs decrypted and contents recovered. This milestone's hint — *"do not assume a single approach will work for all 3 files"* — held true: two passwords were trivial, one required a full wordlist attack.

---

### M3 — Attack (Cracking) / Critical Data Exposure
**Goal:** Find the salaries of all hospital employees and the shareholder details of the hospital.

**How it was done:**
1. Ran `exiftool` against all three decrypted PDFs. `patient_report_3.pdf` contained the key clue in its **Comments** field, left behind by an internal staff member:
   > *"DB backup moved to /old before site migration, do not delete"*
   >
   > Author: `j.malik`
2. This directly disclosed the existence and location of a legacy backup directory (`/old/`) on the production server.
3. Cross-referenced the `Author` field (`j.malik`) against the later-recovered `staff` table — confirmed to match **Jameel Malik, IT Systems Administrator**, the staff member who had evidently left the note.
4. Independently confirmed the exposure via directory brute-forcing (`ffuf`) against the web root, filtering genuine hits from shared-hosting noise by checking real HTTP status codes (`curl -I`) — most `301` redirects were generic cPanel catch-alls, but `/staff/` and `/old/` returned real `200 OK` responses.
5. Found that both directories had **directory listing (autoindex) enabled**:
   - `/staff/` exposed `login.php`
   - `/old/` exposed an unauthenticated, downloadable database backup: `mediroza_db_backup_2019.sql`
6. Downloaded the SQL backup directly (no authentication required) and inspected it.
7. The file contained two tables:
   - **`staff`** — 30 records: full name, job title, department, email, phone, national ID number, monthly salary (ZAR), date joined
   - **`shareholders`** — 10 records: shareholder name, share percentage, shares held, share class

**Result:** ✅ Full staff salary data and shareholder equity structure recovered via an exposed, unauthenticated backup directory — the critical data exposure this milestone was looking for. The discovery trail (PDF metadata → staff member's own note → staff database confirming his identity) provided a fully corroborated, end-to-end evidence chain.

---

### M4 — Pentest Report
**Goal:** Write a professional penetration testing report for the client.

**How it was done:**
Consolidated all findings from M1–M3 into a structured report covering:
1. **Executive Summary** — overview and key findings
2. **Scope & Methodology** — target, tools, approach, limitations
3. **Reconnaissance** — WHOIS, DNS, Nmap results
4. **Findings & Proof of Exploitation** — each vulnerability with evidence and severity rating
5. **Impact Assessment** — risk to patient privacy, employee privacy, and corporate confidentiality
6. **Recommendations & Remediation** — prioritised, actionable fixes
7. **Appendix** — full command reference / evidence log for independent verification

**Result:** ✅ Full professional report delivered (see `/report`).

---

## 🔍 Summary of Findings

| # | Finding | Severity |
|---|---|---|
| 1 | SQL Injection → Authentication Bypass (patient portal login) | Critical |
| 2 | Unauthorized Access to Confidential Patient Records (3 PDFs) | Critical |
| 3 | Weak PDF Encryption Passwords (cracked via JTR / rockyou.txt) | High |
| 4 | Exposed Backup Directory (`/old/`) — Full Database Dump Disclosure | Critical |
| 5 | Exposed Staff Login Directory Listing (`/staff/`) | Medium |

**Overall Engagement Risk Rating: 🔴 CRITICAL**

---

## 🛠️ Tools Used

- **Nmap** — port and service enumeration
- **cURL** — HTTP request inspection and manual verification
- **ffuf / Gobuster** — directory and content discovery
- **ExifTool** — PDF metadata extraction
- **John the Ripper (JTR)** — password cracking
- **rockyou.txt** — dictionary-based password cracking
- **qpdf / pdftotext** — PDF decryption and content extraction


---

## Legal Note

This project was conducted in a controlled, authorised training environment as part of the Networkwalks Cybersecurity Internship. All testing was limited to the explicitly agreed scope and target. Findings, tools, and techniques are documented here for educational and portfolio purposes only.
