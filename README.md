
METASPLOITABLE_2_SECURITY-ASSESSMENT

This is a hands-on cybersecurity mini-project where I performed reconnaissance, network scanning, and vulnerability analysis on Metasploitable 2, an intentionally vulnerable Linux server, all inside a safe, isolated home lab.
-> Internship project completed under EWB Courses as a Cybersecurity Mini Project.
-> Authored by Catherine Angel A, B.E. CSE (Cyber Security).

Objective

-> Stepping into the shoes of a junior security analyst, I set out to answer three core questions about a legacy server: what services are running on it, where its security weaknesses lie, and which issues need immediate fixing.

Lab Setup

-> For the attacking machine, I used a Kali Linux virtual machine.
-> The target machine was a Metasploitable 2 virtual machine assigned the IP address 192.168.56.103.
-> Everything ran inside a VirtualBox host-only network (192.168.56.0/24) completely cut off from the public internet.
-> Every test was conducted strictly on a system I own inside this isolated setup, with zero scanning directed at external or third-party networks.

Methodology

-> First, I practiced passive reconnaissance by gathering public records for nmap.org using tools like whois, dig, nslookup, and crt.sh.
-> Next, I moved to active host discovery and port scanning against the target using Nmap flags such as -sn, -sS -p-, -sV -O, and -sC.
-> Then, I analyzed vulnerabilities by running Nmap Scripting Engine (NSE) scripts alongside WhatWeb and Nikto, cross-referencing my discoveries against CVE and CVSS records on the National Vulnerability Database (NVD).
-> Finally, I tackled deeper manual investigation tasks focusing on Telnet, Ingreslock, NFS, and MySQL.

Key Findings

-> I uncovered a critical backdoor in vsftpd 2.3.4 on the FTP service, tracked as CVE-2011-2523 with a CVSS score of 9.8.
-> I identified a command execution vulnerability in Samba 3.0.20, tracked as CVE-2007-2447 with a medium CVSSv2 score of 6.0.
-> I found the Telnet service left open, which exposes login credentials in plaintext and poses a high risk.
-> I discovered an active Ingreslock backdoor shell listening on port 1524, representing a critical security breach.
-> I verified that the MySQL database root account had an empty password, creating a critical unauthorized access risk.
-> I spotted an NFS misconfiguration exporting the entire root directory (/) to everyone (*), which is another critical exposure.
-> I noted an outdated Apache and PHP stack, a publicly exposed phpinfo.php file, and an enabled HTTP TRACE method, presenting a moderate web security risk.

Repository Contents

-> Catherine_Angel_A_MiniProject_Report.pdf contains my full 8-page security assessment report.
-> TASKS.pdf and TASKS.txt document my passive reconnaissance notes and detailed writeups for the manual challenge tasks.
-> S1.png through S6.png hold the visual evidence screenshots captured during the assessment.
-> allports.txt and quick.txt save the raw Nmap outputs from my full port scan (-p-) and top-1000 port scan.
-> ver.txt and scripts.txt store the results from service version detection and default NSE script scans across FTP, SSH, HTTP, and SMB.
-> ftp_anon.txt and ftp_vuln.txt record the checks for anonymous FTP access and the vsftpd backdoor.
-> smb_os.txt and smb_vuln.txt log the Samba operating system discovery and vulnerability script outputs.
-> whatweb.txt and nikto.txt preserve the web server fingerprinting and vulnerability scan logs.
-> whois.txt captures the passive reconnaissance output gathered for nmap.org.

Tools Used

-> Throughout this assessment, I relied on Nmap 7.991, WhatWeb, Nikto 2.6.0, VirtualBox, Kali Linux, and the National Vulnerability Database (nvd.nist.gov).

Disclaimer

-> I carried out this entire project strictly inside a personal, isolated lab environment for educational purposes, adhering to Sections 43 and 66 of India's Information Technology Act, 2000.
-> No actual exploitation took place beyond the harmless checks explicitly permitted by the course manual, such as running a basic id command to verify the FTP backdoor.

Trainer

-> Guided by Bhanu Prakash at EWB Courses.
