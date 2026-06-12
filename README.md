# Penetration Testing Lab for a University Portal Simulation

This repository documents a course project on web application penetration testing, built around a controlled lab that simulates a university distance-learning portal. The project covers reconnaissance, service enumeration, web security testing, vulnerability analysis, risk assessment, and remediation planning.

> Ethical note: intrusive testing and exploitation were performed only in a self-hosted lab environment. The real public website was used only for passive/public information gathering and non-invasive checks.

## Project Scope

- Built a virtual lab with Kali Linux, pfSense Firewall, Windows Client, Ubuntu Server, LiteSpeed/OpenLiteSpeed, MySQL, and a WordPress-based web application.
- Performed reconnaissance and technology fingerprinting using DNS lookup, WhatWeb, Wappalyzer, Nmap, Masscan, Gobuster, Dirsearch, Curl, Nikto, WPScan, and sqlmap.
- Assessed exposed services, web server configuration, HTTP security headers, directory/file exposure, WordPress endpoints, plugin risks, and access-control behavior.
- Demonstrated attack paths in the isolated lab, including file upload abuse, SQL Injection, weak access control, and privilege escalation.
- Produced a risk matrix and remediation plan based on practical impact and implementation priority.

## Methodology

1. **Planning and Scope Definition**
   - Defined test boundaries, lab architecture, network zones, target services, and safety rules.

2. **Information Gathering**
   - Collected DNS, HTTP header, web technology, service, and directory structure information.

3. **Lab Deployment**
   - Recreated a controlled test environment using pfSense, Ubuntu Server, MySQL, OpenLiteSpeed, and WordPress.

4. **Security Testing**
   - Tested external and internal network access, firewall behavior, web server exposure, WordPress configuration, vulnerable plugins, and database interaction.

5. **Risk Analysis**
   - Classified findings by impact and likelihood, then mapped them to affected assets and business risks.

6. **Remediation Planning**
   - Proposed fixes for high-risk issues first, followed by hardening and monitoring improvements.

## Key Findings

| Finding | Risk | Impact |
|---|---:|---|
| Unrestricted file upload | Critical | Remote code execution and server compromise |
| SQL Injection in a WordPress plugin | Critical | Database extraction and privilege escalation |
| Broken access control | High | Unauthorized access to administrative actions |
| Exposed diagnostic files/configuration | High | Disclosure of internal paths, versions, and environment details |
| Missing HTTP security headers | Medium | Increased exposure to clickjacking, MIME sniffing, and downgrade-related risks |
| Directory/resource exposure | Medium | Supports reconnaissance and further exploitation |

## Remediation Highlights

- Enforce strict upload validation using extension allowlists, MIME/magic-byte checks, randomized filenames, non-webroot storage, and execution blocking in upload directories.
- Replace dynamic SQL construction with prepared statements, strict input validation, and least-privilege database accounts.
- Validate authorization server-side for every administrative or sensitive operation.
- Remove diagnostic files such as `phpinfo.php`, backup files, exposed readme files, and unused configuration artifacts.
- Add security headers such as `Content-Security-Policy`, `X-Frame-Options` or `frame-ancestors`, `X-Content-Type-Options`, `Strict-Transport-Security`, and `Referrer-Policy`.
- Disable or restrict unnecessary WordPress features such as XML-RPC and public cron endpoints.
- Enable logging, alerting, rate limiting, backups, and post-remediation retesting.

## Skills Demonstrated

- Web application penetration testing
- Network and service enumeration
- WordPress security testing
- Vulnerability validation in a controlled lab
- Firewall and network segmentation testing
- Risk assessment and remediation planning
- Technical reporting and security communication

## Repository Contents

- `portfolio_report_public.pdf`: public-friendly report version with personal/team assessment pages removed.
- `CV_DESCRIPTION.md`: short project descriptions for CV, LinkedIn, or GitHub profile.
- `PUBLICATION_NOTES.md`: checklist before publishing this project publicly.

## Disclaimer

This project is for education and authorized security testing only. Do not scan, exploit, or attempt to access systems without explicit permission.
