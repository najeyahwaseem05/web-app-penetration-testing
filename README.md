# Web Application Penetration Testing

A hands-on assessment of SQL injection and cross-site scripting (XSS) in deliberately vulnerable web apps, with fixes for each finding.

> **All testing was done in an isolated lab** on apps that are built to be vulnerable. The accounts and password hashes in the screenshots are the sample data that ships with DVWA. Do not use these techniques on systems you do not have permission to test.

![SQL injection returning every user](images/sqli_auth_bypass.png)

## Overview

The lab ran WebSploit Labs containers with Docker on a Kali Linux virtual machine. The team tested the apps by hand first, then repeated the SQL injection with sqlmap to compare the two approaches.

## Key results

| Finding | What was shown | Recommended fix |
|---|---|---|
| Authentication bypass and SQL injection | Input such as `' OR '1'='1` returned every user record | Prepared statements |
| Error-based SQL injection | Error messages revealed that the database was MySQL | Generic error messages, with details logged on the server |
| Union-based SQL injection | Usernames and password hashes were read from the `users` table | Prepared statements and least-privilege database accounts |
| Reflected XSS | Scripts in the input ran straight away in the browser | Output encoding |
| Stored XSS | A saved script ran each time the page was opened | Output encoding and server-side validation |
| Filter bypass | An SVG tag got past a filter that only blocked script tags | Encoding instead of blocklists, plus a Content Security Policy |
| Cookie access | A script could read the session cookie | Output encoding and a Content Security Policy |

| Union-based SQL injection | Stored XSS |
|---|---|
| ![Union-based SQL injection](images/sqli_union.png) | ![Stored XSS](images/xss_stored.png) |

## Tools used

Kali Linux, VirtualBox, Docker, WebSploit Labs, DVWA, OWASP Juice Shop, sqlmap

## What is in the repo

| Folder | Contents |
|---|---|
| `reports/` | Full penetration testing report with every step, payload and fix |
| `images/` | Selected screenshots from the report |

## How to set up the lab

Use an isolated Kali Linux virtual machine:

```bash
git clone https://github.com/The-Art-of-Hacking/websploit.git
cd websploit
sudo bash install.sh
sudo docker ps
```

![Lab containers running](images/lab_containers.png)

## Team

Najeyah Waseem, Iqra Fatima and Sara Imran. Instructor: Dr. Sohail Khan.

## Course and licence

CS4069 Ethical Hacking, Effat University, Spring 2026. Shared for education and portfolio use.
