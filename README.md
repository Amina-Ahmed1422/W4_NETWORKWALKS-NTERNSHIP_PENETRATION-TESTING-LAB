# W4_NETWORKWALKS-NTERNSHIP_PENETRATION-TESTING-LAB
A black-box penetration test was carried out against medirozahospital.com, a simulated hospital web application provided by Networkwalks  Academy as the week 4 capstone's authorized training target .The engagement was scoped around four project milestine (M1-M4),and every observation below was independently confirmed with screenshot evidence before.
Impact Exposure of Protected Health Information (PHI) belonging to multiple patients to an unauthenticated/unauthorized party.
Evidence
Finding 4 – Weak PDF Encryption
Severity: High CWE: CWE-326 (Inadequate Encryption Strength) / CWE-521 (Weak Password Requirements)
Description All three laboratory report PDFs were protected with PDF standard encryption (R3 / 128-bit), but used weak, common passwords. Each file's password hash was extracted and run through a dictionary attack tool, successfully recovering all three passwords within the first few attempts of a 100-entry wordlist.
File Recovered Password    
patient_report_1.pdf 123456    
patient_report_2.pdf password    
patient_report_3.pdf !@#$%^&    
Impact Weak password protection meant the encryption provided no real security; all three confidential reports were fully decrypted and readable.
Finding 5 – Critical Sensitive Data Exposure (Database Backup)
Severity: Critical CWE: CWE-200 / CWE-538 (File and Directory Information Exposure) / CWE-548 (Directory Listing)
Description Directory listing was found enabled on /old/ (one of the paths disclosed via robots.txt in Finding 1), exposing a publicly downloadable, unauthenticated database backup file:
https://medirozahospital.com/old/mediroza_db_backup_2019.sql
The file was retrieved directly via wget with no authentication required, and contained two tables: staff and shareholders.
Staff Records (30 employees)
Columns: full name, job title, department, email, phone, national ID, monthly salary (ZAR), date joined.
# Full Name Job Title Department Monthly Salary (ZAR) Date Joined
1 Dr. Rajesh Naidoo Chief Pathologist Diagnostics Lab 138,000 2009-03-16
2 Sarah Botha Chief Financial Officer Finance 152,000 2011-07-01
3 Dr. Johan van der Merwe Medical Director Management 160,000 2007-01-22
4 Dr. Anita Naicker Consultant Cardiologist Cardiology 132,000 2012-09-10
5 Dr. Ahmed Kara Consultant Physician Internal Medicine 128,000 2013-02-18
6 Dr. Yusuf Cassim Senior Registrar Emergency & Trauma 74,000 2010-11-15
7 Michael Roberts HR Director Human Resources 96,000 2010-11-15
8 Susan Pretorius HR Officer Human Resources 32,000 2016-08-23
9 Jameel Malik IT Systems Administrator IT 58,000 2012-09-10
10 Thabo Molefe Network Engineer IT 46,000 2017-10-02
11 Nomvula Khumalo Registered Nurse Emergency & Trauma 34,000 2016-01-19
12 Lerato Mokoena Registered Nurse Pediatrics 33,000 2017-06-07
13 Bongani Ndlovu Registered Nurse Cardiology 35,000 2015-12-01
14 Zanele Mahlangu Nursing Sister Theatre 42,000 2013-03-25
15 Kagiso Sithole Pharmacist Pharmacy 61,000 2014-09-08
16 Naledi Zulu Pharmacy Assistant Pharmacy 26,000 2019-02-14
17 Themba Nkosi Radiographer Radiology 44,000 2016-07-30
18 Palesa Radebe Radiographer Radiology 43,000 2017-04-11
19 Deepak Pillay Lab Technologist Diagnostics Lab 41,000 2015-05-20
20 Kavitha Govender Lab Technician Diagnostics Lab 35,000 2018-08-06
21 Dr. Suresh Moodley Consultant Radiologist Radiology 130,000 2012-02-28
22 Dr. Fatima Patel Pediatrician Pediatrics 118,000 2013-10-17
23 Nisha Singh Physiotherapist Rehabilitation 48,000 2016-11-09
24 Dr. Vikram Chetty Anaesthetist Theatre 135,000 2011-06-13
25 David Smith Facilities Manager Operations 52,000 2014-01-27
26 Karen O'Connor Billing Administrator Finance 29,000 2018-03-19
27 James Wilson Security Supervisor Operations 27,000 2019-09-02
28 Linda Fourie Receptionist Front Office 19,000 2020-02-10
29 Peter van Wyk Procurement Officer Supply Chain 38,000 2015-08-24
30 Andile Mbeki Ward Clerk Administration 21,000 2019-11-05
(Full records in the raw SQL export also include email, phone, and national ID for each employee.)
Notable entries:
Highest salary: Dr. Johan van der Merwe (Medical Director) – R160,000
IT Systems Administrator (j.malik) – R58,000
Lowest salary: Linda Fourie (Receptionist) – R19,000
Shareholder Records (10 entities)
Shareholder Share % Shares Held Share Class  
Dr. Rajesh Naidoo 18.0% 180,000 Ordinary  
Cedar Health Holdings (Pty) Ltd 15.0% 150,000 Ordinary  
0% 110,000 Ordinary  
Thabo Molefe 10.0% 100,000 Ordinary  
Sarah Botha 9.0% 90,000 Ordinary  
Dr. Ahmed Kara 8.0% 80,000 Preferential  
Naledi Zulu 7.0% 70,000 Ordinary  
Michael Roberts 6.0% 60,000 Ordinary  
Dr. Vikram Chetty 4.0% 40,000 Preferential  
Impact Complete, unauthenticated exposure of employee compensation data (including national ID numbers and contact details) and the hospital's full corporate ownership structure — a severe breach of employee privacy and corporate confidentiality.
Evidence
4. Risk Rating Summary
# Finding Severity CWE  
1 Sensitive Path Disclosure (robots.txt) Medium CWE-200  
2 SQL Injection Authentication Bypass Critical CWE-89  
3 Unauthorized Access to Patient Reports High CWE-284/862  
4 Weak PDF Password Protection High CWE-326/521  
5 Public Database Backup (Staff + Shareholders) Critical CWE-200/538/548  
Overall Risk Rating: Critical
5. Recommendations and Remediation
Immediate (Critical)
Immediately remove public access to the /old/ directory and disable directory listing on the web server.
Delete or relocate the database backup file to a secure, access-controlled storage location.
Fix the SQL Injection vulnerability in /patient/login.php using parameterized queries / prepared statements.
Short-term
Implement generic error messages on the login form to prevent username enumeration.
Replace weak PDF password protection with proper access control or stronger, randomly generated passwords/encryption.
Remove sensitive directory names from robots.txt; rely on server-side access control instead of crawler directives to hide paths.
Long-term
Implement formal data classification and secure backup policies (e.g., encrypted backups stored outside the web root).
Conduct regular security assessments and penetration tests.
Consider deploying a Web Application Firewall (WAF) to detect and block injection attempts.
6. Conclusion
This engagement demonstrated how several individually moderate findings — a disclosed path in robots.txt, a SQL Injection flaw, and weak PDF passwords — can be chained together to achieve full compromise of both Protected Health Information (PHI) and highly sensitive corporate data (employee salaries and shareholder structure).
The most severe finding was the publicly accessible, unauthenticated database backup in /old/, which alone warrants immediate remediation. All findings should be addressed according to the priority indicated in Section 5.
Disclaimer This report was prepared as part of an authorized educational penetration testing exercise conducted under written authorization from Networkwalks Academy. All data referenced is fictional and exists solely for training purposes.
End of Report
Penetration Testing Report
Mediroza General Hospital
Item Detail    
Engagement Type Black-box Penetration Test    
Target https://medirozahospital.com    
Client Mediroza General Hospital    
Batch / Week B084 | Week 4    
Duration 5 Days    
Tester Muhammad Rizki Saputra    
Date 26 November 2026    
Authorization Written authorization provided by Networkwalks Academy    
1. Executive Summary
A black-box penetration test was conducted against the Mediroza General Hospital web application as part of an authorized training exercise by Networkwalks Academy.
The assessment successfully identified and exploited a chain of vulnerabilities that led to complete compromise of confidential patient data and internal corporate information. Starting from a simple reconnaissance step (robots.txt), the attack chain escalated into an authentication bypass via SQL Injection, unauthorized retrieval of encrypted patient lab reports, and ultimately the discovery of a publicly accessible database backup containing staff salaries and shareholder records.
Key Findings:
Sensitive directories (/patient/, /staff/, /old/) disclosed via robots.txt
Critical SQL Injection authentication bypass on the Patient Portal (/patient/login.php)
Unauthorized retrieval of 3 confidential patient laboratory reports (PHI)
Successful recovery of weak PDF encryption passwords using a dictionary attack
Replace weak PDF password protection with proper access control or stronger, randomly generated passwords/encryption.
Remove sensitive directory names from robots.txt; rely on server-side access control instead of crawler directives to hide paths.
Long-term
Implement formal data classification and secure backup policies (e.g., encrypted backups stored outside the web root).
Conduct regular security assessments and penetration tests.
Consider deploying a Web Application Firewall (WAF) to detect and block injection attempts.
6. Conclusion
This engagement demonstrated how several individually moderate findings — a disclosed path in robots.txt, a SQL Injection flaw, and weak PDF passwords — can be chained together to achieve full compromise of both Protected Health Information (PHI) and highly sensitive corporate data (employee salaries and shareholder structure).
The most severe finding was the publicly accessible, unauthenticated database backup in /old/, which alone warrants immediate remediation. All findings should be addressed according to the priority indicated in Section 5.
Disclaimer This report was prepared as part of an authorized educational penetration testing exercise conducted under written authorization from Networkwalks Academy. All data referenced is fictional and exists solely for training purposes.
# End of Report
Staff Records (30 employees)
Columns: full name, job title, department, email, phone, national ID, monthly salary (ZAR), date joined.
# Full Name Job Title Department Monthly Salary (ZAR) Date Joined
1 Dr. Rajesh Naidoo Chief Pathologist Diagnostics Lab 138,000 2009-03-16
2 Sarah Botha Chief Financial Officer Finance 152,000 2011-07-01
3 Dr. Johan van der Merwe Medical Director Management 160,000 2007-01-22
4 Dr. Anita Naicker Consultant Cardiologist Cardiology 132,000 2012-09-10
5 Dr. Ahmed Kara Consultant Physician Internal Medicine 128,000 2013-02-18
6 Dr. Yusuf Cassim Senior Registrar Emergency & Trauma 74,000 2010-11-15
7 Michael Roberts HR Director Human Resources 96,000 2010-11-15
8 Susan Pretorius HR Officer Human Resources 32,000 2016-08-23
9 Jameel Malik IT Systems Administrator IT 58,000 2012-09-10
10 Thabo Molefe Network Engineer IT 46,000 2017-10-02
11 Nomvula Khumalo Registered Nurse Emergency & Trauma 34,000 2016-01-19
12 Lerato Mokoena Registered Nurse Pediatrics 33,000 2017-06-07
13 Bongani Ndlovu Registered Nurse Cardiology 35,000 2015-12-01
14 Zanele Mahlangu Nursing Sister Theatre 42,000 2013-03-25
15 Kagiso Sithole Pharmacist Pharmacy 61,000 2014-09-08
16 Naledi Zulu Pharmacy Assistant Pharmacy 26,000 2019-02-14
17 Themba Nkosi Radiographer Radiology 44,000 2016-07-30
18 Palesa Radebe Radiographer Radiology 43,000 2017-04-11
19 Deepak Pillay Lab Technologist Diagnostics Lab 41,000 2015-05-20
20 Kavitha Govender Lab Technician Diagnostics Lab 35,000 2018-08-06
21 Dr. Suresh Moodley Consultant Radiologist Radiology 130,000 2012-02-28
22 Dr. Fatima Patel Pediatrician Pediatrics 118,000 2013-10-17
23 Nisha Singh Physiotherapist Rehabilitation 48,000 2016-11-09
24 Dr. Vikram Chetty Anaesthetist Theatre 135,000 2011-06-13
25 David Smith Facilities Manager Operations 52,000 2014-01-27
26 Karen O'Connor Billing Administrator Finance 29,000 2018-03-19
27 James Wilson Security Supervisor Operations 27,000 2019-09-02
28 Linda Fourie Receptionist Front Office 19,000 2020-02-10
29 Peter van Wyk Procurement Officer Supply Chain 38,000 2015-08-24
30 Andile Mbeki Ward Clerk Administration 21,000 2019-11-05
(Full records in the raw SQL export also include email, phone, and national ID for each employee.)
Notable entries:
Highest salary: Dr. Johan van der Merwe (Medical Director) – R160,000
IT Systems Administrator (j.malik) – R58,000
Lowest salary: Linda Fourie (Receptionist) – R19,000
Shareholder Records (10 entities)
Shareholder Share % Shares Held Share Class  
Dr. Rajesh Naidoo 18.0% 180,000 Ordinary  
Cedar Health Holdings (Pty) Ltd 15.0% 150,000 Ordinary  
Dr. Johan van der Merwe 12.0% 120,000 Ordinary  
Reddy Family Trust 11.0% 110,000 Ordinary  
Thabo Molefe 10.0% 100,000 Ordinary  
Sarah Botha 9.0% 90,000 Ordinary  
Dr. Ahmed Kara 8.0% 80,000 Preferential  
Naledi Zulu 7.0% 70,000 Ordinary  
Michael Roberts 6.0% 60,000 Ordinary  
Dr. Vikram Chetty 4.0% 40,000 Preferential  
Impact Complete, unauthenticated exposure of employee compensation data (including national ID numbers and contact details) and the hospital's full corporate ownership structure — a severe breach of employee privacy and corporate confidentiality.
Evidence
4. Risk Rating Summary
# Finding Severity CWE  
1 Sensitive Path Disclosure (robots.txt) Medium CWE-200  
2 SQL Injection Authentication Bypass Critical CWE-89  
3 Unauthorized Access to Patient Reports High CWE-284/862  
4 Weak PDF Password Protection High CWE-326/521  
5 Public Database Backup (Staff + Shareholders) Critical CWE-200/538/548  
Overall Risk Rating: Critical
5. Recommendations and Remediation
Immediate (Critical)
Immediately remove public access to the /old/ directory and disable directory listing on the web server.
Delete or relocate the database backup file to a secure, access-controlled storage location.
Fix the SQL Injection vulnerability in /patient/login.php using parameterized queries / prepared statements.
Short-term
Implement generic error messages on the login form to prevent username enumeration.
Penetration Testing Report
Mediroza General Hospital
Item Detail    
Engagement Type Black-box Penetration Test    
Target https://medirozahospital.com    
Client Mediroza General Hospital    
Batch / Week B084 | Week 4    
Duration 5 Days    
Tester Muhammad Rizki Saputra    
Date 26 November 2026    
Authorization Written authorization provided by Networkwalks Academy    
1. Executive Summary
A black-box penetration test was conducted against the Mediroza General Hospital web application as part of an authorized training exercise by Networkwalks Academy.
The assessment successfully identified and exploited a chain of vulnerabilities that led to complete compromise of confidential patient data and internal corporate information. Starting from a simple reconnaissance step (robots.txt), the attack chain escalated into an authentication bypass via SQL Injection, unauthorized retrieval of encrypted patient lab reports, and ultimately the discovery of a publicly accessible database backup containing staff salaries and shareholder records.
Key Findings:
Sensitive directories (/patient/, /staff/, /old/) disclosed via robots.txt
Critical SQL Injection authentication bypass on the Patient Portal (/patient/login.php)
Unauthorized retrieval of 3 confidential patient laboratory reports (PHI)
Successful recovery of weak PDF encryption passwords using a dictionary attack
Public exposure of an internal database backup (mediroza_db_backup_2019.sql) containing staff salaries and shareholder details
Overall Risk Rating: Critical
2. Scope and Methodology
2.1 Scope
Target : https://medirozahospital.com
Type : Full black-box web application penetration test
Authorization: Written authorization from Networkwalks Academy
2.2 Rules of Engagement
Testing limited to the target domain only
No social engineering
No denial-of-service testing
No testing outside the approved scope
2.3 Methodology
Reconnaissance (robots.txt, directory enumeration)
Authentication mechanism analysis
Input validation testing (SQL Injection)
Document retrieval and cryptographic analysis (dictionary attack on PDF encryption)
Metadata/content analysis of decrypted files
Sensitive data exposure assessment (public directory listing)
3. Findings and Proof of Exploitation
Finding 1 – Sensitive Path Disclosure via robots.txt
Severity: Medium CWE: CWE-200 (Exposure of Sensitive Information)
Description The file https://medirozahospital.com/robots.txt disclosed three sensitive, non-public directories intended to be hidden from search engine crawlers:
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
Sitemap: https://medirozahospital.com/sitemap.xml
Impact This allowed the application's internal structure to be mapped without active scanning, directly pointing to the /patient/ portal (later exploited) and the /old/ directory (later found to expose a database backup).
Evidence
Finding 2 – SQL Injection Authentication Bypass
Severity: Critical CWE: CWE-89 (SQL Injection)
Description The login form at /patient/login.php was vulnerable to SQL Injection in both the username and password fields. Submitting a comment-based payload bypassed the authentication logic entirely and granted access to the Patient Portal without valid credentials.
Payload used:
Username: admin' --
Password: admin' #
Impact Full unauthorized access to the restricted Patient Portal (/patient/portal.php), exposing confidential laboratory reports belonging to other patients.
Evidence
Finding 3 – Unauthorized Access to Patient Laboratory Reports
Severity: High CWE: CWE-284 / CWE-862 (Improper / Missing Authorization)
Description After bypassing authentication, the Patient Portal displayed three confidential pathology reports that did not belong to the tester's (non-existent) account:
Patient Lab Ref Date Format  
S. Dlamini LR-2024-1187 2024-11-04 PDF (encrypted)  
P. Reddy LR-2024-1192 2024-11-05 PDF (encrypted)  
E. Thompson LR-2024-1205 2024-11-06 PDF (encrypted)  
All three files were downloaded as patient_report_1.pdf, patient_report_2.pdf, and patient_report_3.pdf.
Public exposure of an internal database backup (mediroza_db_backup_2019.sql) containing staff salaries and shareholder details
Overall Risk Rating: Critical
2. Scope and Methodology
2.1 Scope
Target : https://medirozahospital.com
Type : Full black-box web application penetration test
Authorization: Written authorization from Networkwalks Academy
2.2 Rules of Engagement
Testing limited to the target domain only
No social engineering
No denial-of-service testing
No testing outside the approved scope
2.3 Methodology
Reconnaissance (robots.txt, directory enumeration)
Authentication mechanism analysis
Input validation testing (SQL Injection)
Document retrieval and cryptographic analysis (dictionary attack on PDF encryption)
Metadata/content analysis of decrypted files
Sensitive data exposure assessment (public directory listing)
3. Findings and Proof of Exploitation
Finding 1 – Sensitive Path Disclosure via robots.txt
Severity: Medium CWE: CWE-200 (Exposure of Sensitive Information)
Description The file https://medirozahospital.com/robots.txt disclosed three sensitive, non-public directories intended to be hidden from search engine crawlers:
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
Sitemap: https://medirozahospital.com/sitemap.xml
Impact This allowed the application's internal structure to be mapped without active scanning, directly pointing to the /patient/ portal (later exploited) and the /old/ directory (later found to expose a database backup).
Evidence
Finding 2 – SQL Injection Authentication Bypass
Severity: Critical CWE: CWE-89 (SQL Injection)
Description The login form at /patient/login.php was vulnerable to SQL Injection in both the username and password fields. Submitting a comment-based payload bypassed the authentication logic entirely and granted access to the Patient Portal without valid credentials.
Payload used:
Username: admin' --
Password: admin' #
Impact Full unauthorized access to the restricted Patient Portal (/patient/portal.php), exposing confidential laboratory reports belonging to other patients.
Evidence
Finding 3 – Unauthorized Access to Patient Laboratory Reports
Severity: High CWE: CWE-284 / CWE-862 (Improper / Missing Authorization)
Description After bypassing authentication, the Patient Portal displayed three confidential pathology reports that did not belong to the tester's (non-existent) account:
Patient Lab Ref Date Format  
S. Dlamini LR-2024-1187 2024-11-04 PDF (encrypted)  
P. Reddy LR-2024-1192 2024-11-05 PDF (encrypted)  
E. Thompson LR-2024-1205 2024-11-06 PDF (encrypted)  
All three files were downloaded as patient_report_1.pdf, patient_report_2.pdf, and patient_report_3.pdf.
Impact Exposure of Protected Health Information (PHI) belonging to multiple patients to an unauthenticated/unauthorized party.
Evidence
Finding 4 – Weak PDF Encryption
Severity: High CWE: CWE-326 (Inadequate Encryption Strength) / CWE-521 (Weak Password Requirements)
Description All three laboratory report PDFs were protected with PDF standard encryption (R3 / 128-bit), but used weak, common passwords. Each file's password hash was extracted and run through a dictionary attack tool, successfully recovering all three passwords within the first few attempts of a 100-entry wordlist.
File Recovered Password    
patient_report_1.pdf 123456    
patient_report_2.pdf password    
patient_report_3.pdf !@#$%^&    
Impact Weak password protection meant the encryption provided no real security; all three confidential reports were fully decrypted and readable.
Finding 5 – Critical Sensitive Data Exposure (Database Backup)
Severity: Critical CWE: CWE-200 / CWE-538 (File and Directory Information Exposure) / CWE-548 (Directory Listing)
Description Directory listing was found enabled on /old/ (one of the paths disclosed via robots.txt in Finding 1), exposing a publicly downloadable, unauthenticated database backup file:
https://medirozahospital.com/old/mediroza_db_backup_2019.sql
The file was retrieved directly via wget with no authentication required, and contained two tables: staff and shareholders.
Public exposure of an internal database backup (mediroza_db_backup_2019.sql) containing staff salaries and shareholder details
Overall Risk Rating: Critical
2. Scope and Methodology
2.1 Scope
Target : https://medirozahospital.com
Type : Full black-box web application penetration test
Authorization: Written authorization from Networkwalks Academy
2.2 Rules of Engagement
Testing limited to the target domain only
No social engineering
No denial-of-service testing
No testing outside the approved scope
2.3 Methodology
Reconnaissance (robots.txt, directory enumeration)
Authentication mechanism analysis
Input validation testing (SQL Injection)
Document retrieval and cryptographic analysis (dictionary attack on PDF encryption)
Metadata/content analysis of decrypted files
Sensitive data exposure assessment (public directory listing)
3. Findings and Proof of Exploitation
Finding 1 – Sensitive Path Disclosure via robots.txt
Severity: Medium CWE: CWE-200 (Exposure of Sensitive Information)
Description The file https://medirozahospital.com/robots.txt disclosed three sensitive, non-public directories intended to be hidden from search engine crawlers:
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
Sitemap: https://medirozahospital.com/sitemap.xml
Impact This allowed the application's internal structure to be mapped without active scanning, directly pointing to the /patient/ portal (later exploited) and the /old/ directory (later found to expose a database backup).
Evidence
Finding 2 – SQL Injection Authentication Bypass
Severity: Critical CWE: CWE-89 (SQL Injection)
Description The login form at /patient/login.php was vulnerable to SQL Injection in both the username and password fields. Submitting a comment-based payload bypassed the authentication logic entirely and granted access to the Patient Portal without valid credentials.
Payload used:
Username: admin' --
Password: admin' #
Impact Full unauthorized access to the restricted Patient Portal (/patient/portal.php), exposing confidential laboratory reports belonging to other patients.
Evidence
Finding 3 – Unauthorized Access to Patient Laboratory Reports
Severity: High CWE: CWE-284 / CWE-862 (Improper / Missing Authorization)
Description After bypassing authentication, the Patient Portal displayed three confidential pathology reports that did not belong to the tester's (non-existent) account:
Patient Lab Ref Date Format  
S. Dlamini LR-2024-1187 2024-11-04 PDF (encrypted)  
P. Reddy LR-2024-1192 2024-11-05 PDF (encrypted)  
E. Thompson LR-2024-1205 2024-11-06 PDF (encrypted)  
All three files were downloaded as patient_report_1.pdf, patient_report_2.pdf, and patient_report_3.pdf.
Impact Exposure of Protected Health Information (PHI) belonging to multiple patients to an unauthenticated/unauthorized party.
Evidence
Finding 4 – Weak PDF Encryption
Severity: High CWE: CWE-326 (Inadequate Encryption Strength) / CWE-521 (Weak Password Requirements)
Description All three laboratory report PDFs were protected with PDF standard encryption (R3 / 128-bit), but used weak, common passwords. Each file's password hash was extracted and run through a dictionary attack tool, successfully recovering all three passwords within the first few attempts of a 100-entry wordlist.
File Recovered Password    
patient_report_1.pdf 123456    
patient_report_2.pdf password    
patient_report_3.pdf !@#$%^&    
Impact Weak password protection meant the encryption provided no real security; all three confidential reports were fully decrypted and readable.
Finding 5 – Critical Sensitive Data Exposure (Database Backup)
Severity: Critical CWE: CWE-200 / CWE-538 (File and Directory Information Exposure) / CWE-548 (Directory Listing)
Description Directory listing was found enabled on /old/ (one of the paths disclosed via robots.txt in Finding 1), exposing a publicly downloadable, unauthenticated database backup file:
https://medirozahospital.com/old/mediroza_db_backup_2019.sql
The file was retrieved directly via wget with no authentication required, and contained two tables: staff and shareholders.
Dr. Johan van der Merwe 12.0% 120,000 Ordinary  
Reddy Family Trust 11.
