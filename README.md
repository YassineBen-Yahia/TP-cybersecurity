# DVWA Vulnerabilities — Lab Writeups, Code & Screenshots

Hands-on documentation of the vulnerabilities in **DVWA (Damn Vulnerable Web Application)**, exploited in a local Docker lab. Each vulnerability has its own folder containing the **real vulnerable PHP source** (per security level), an explanation of *why* it is exploitable, the **payloads** used, and **screenshots** of the attack succeeding.

Official DVWA project: https://github.com/digininja/DVWA

---

## ⚠ Important — Legal & Safety

> DVWA is **deliberately insecure**. Only ever run it on a machine you own, bound to `localhost`, and **never** expose it to the internet or any untrusted network. Everything here is for authorised learning and defensive security education only. Do not use these techniques against systems you do not own or have explicit written permission to test.

---

## Purpose

- Document each DVWA vulnerability with its underlying vulnerable code.
- Show how the same bug behaves across the **Low / Medium / High** security levels and how each "fix" is bypassed.
- Capture real evidence (screenshots) of successful exploitation in a contained lab.
- Record the correct **mitigations** for each class of bug.

---

## My Lab Environment

- **Host:** Windows 11 + Docker Desktop
- **Target:** DVWA (`ghcr.io/digininja/dvwa`) + MariaDB, via [`docker-compose.yml`](./docker-compose.yml)
- **Web UI:** http://127.0.0.1:4280 (bound to localhost only) — login `admin` / `password`
- **Tooling:** Python + Playwright driving system Chrome ([`tools/capture_screenshots.py`](./tools/capture_screenshots.py)) to perform each attack and capture screenshots; `curl` for setup.

---

## Lab Setup (Docker)

```bash
# 1. Start DVWA + database
docker compose up -d

# 2. Open the app and initialise the DB
#    http://127.0.0.1:4280  ->  login admin / password
#    then click "Create / Reset Database" on the setup page

# 3. (optional) Reproduce all screenshots
pip install playwright
python tools/capture_screenshots.py

# 4. Tear down (wipes the database volume)
docker compose down -v
```

Set the difficulty under **DVWA Security** (Low / Medium / High) before testing each level.

---

## Vulnerabilities Documented

All **15 DVWA vulnerability modules** are documented here. Each folder holds the vulnerable source (`source/<level>.php`) and a writeup. The 8 core modules also include live-exploitation screenshots in `screenshots/`.

| # | Vulnerability | Writeup | Screenshots |
|---|---------------|---------|-------------|
| 1 | Brute Force | [brute-force](./brute-force/README.md) | ✅ |
| 2 | Command Injection | [command-injection](./command-injection/README.md) | ✅ |
| 3 | CSRF | [csrf](./csrf/README.md) | ✅ |
| 4 | File Upload | [file-upload](./file-upload/README.md) | ✅ |
| 5 | SQL Injection | [sql-injection](./sql-injection/README.md) | ✅ |
| 6 | SQL Injection (Blind) | [sql-injection-blind](./sql-injection-blind/README.md) | ✅ |
| 7 | XSS (Reflected) | [xss-reflected](./xss-reflected/README.md) | ✅ |
| 8 | XSS (Stored) | [xss-stored](./xss-stored/README.md) | ✅ |
| 9 | Weak Session IDs | [weak-session-ids](./weak-session-ids/README.md) | code |
| 10 | XSS (DOM) | [xss-dom](./xss-dom/README.md) | code |
| 11 | CSP Bypass | [csp-bypass](./csp-bypass/README.md) | code |
| 12 | JavaScript Attacks | [javascript-attacks](./javascript-attacks/README.md) | code |
| 13 | Authorisation Bypass | [authorisation-bypass](./authorisation-bypass/README.md) | code |
| 14 | Open HTTP Redirect | [open-http-redirect](./open-http-redirect/README.md) | code |
| 15 | Cryptography | [cryptography](./cryptography/README.md) | code |

---

## Full Report

A complete LaTeX writeup of the whole engagement is in [`report/dvwa-report.tex`](./report/dvwa-report.tex). Compile it to PDF with any LaTeX engine, e.g.:

```bash
pdflatex report/dvwa-report.tex      # or: tectonic report/dvwa-report.tex
```

---

## Repository Layout

```
.
├── docker-compose.yml          # DVWA + MariaDB lab stack
├── tools/
│   └── capture_screenshots.py  # Playwright attack+screenshot automation
├── report/
│   └── dvwa-report.tex         # full LaTeX report (compile to PDF)
├── <vulnerability>/
│   ├── README.md               # writeup: code, payloads, screenshots, mitigation
│   ├── source/{low,medium,high,impossible}.php   # real DVWA vulnerable source
│   └── screenshots/{low,medium,high}.png          # evidence (core 8)
└── ...
```
