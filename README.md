# 🛡️ Vulnerability Assessment Report – testasp.vulnweb.com

<p align="left">
  <img src="https://img.shields.io/badge/Future%20Interns-Cyber%20Security%20Task%201-168BCB" alt="Future Interns - Cyber Security Task 1">
  <img src="https://img.shields.io/badge/Focus-Web%20Vulnerability%20Assessment-168BCB" alt="Focus - Web Vulnerability Assessment">
  <img src="https://img.shields.io/badge/License-MIT-97CA00" alt="License - MIT">
</p>

A passive, read-only security assessment of a public demonstration website, written for a non-technical business audience.


## Website tested

`http://testasp.vulnweb.com` – the Acunetix "acuforum" demo site. It is deliberately vulnerable and published by Acunetix for security testing and training, so it is a permitted target. The site's own banner states this.

## Scope

**In scope (passive, read-only):**
- Viewing public pages in a normal browser
- Checking HTTP response headers and cookie attributes
- Reviewing page source for information disclosure
- Basic port and service exposure check (Nmap, top 1,000 ports, default-level scan)

**Out of scope / not performed:**
- Login bypass, brute force, or credential guessing
- Exploitation of any weakness (including SQL injection)
- Denial-of-service or load testing
- Submitting forms or changing any request parameter

No exploitation was attempted. Findings are based only on what the site openly reveals.

## Tools used

| Tool | Purpose |
|---|---|
| Browser DevTools (Chrome) | Request/response headers, cookies, page source |
| curl | Capturing response headers from the command line |
| Nmap 7.993 | Port exposure and service/version detection |
| Canva | Report design |

## Summary of findings

| Risk | Count |
|---|---|
| High | 2 |
| Medium | 4 |
| Low | 5 |
| **Total** | **11** |

| ID | Finding | Risk |
|---|---|---|
| F1 | No HTTPS (login, register and session cookie sent unencrypted) | High |
| F2 | Outdated web server (Microsoft IIS 8.5) | High |
| F3 | Session cookie missing security flags | Medium |
| F4 | Missing Content-Security-Policy | Medium |
| F5 | Missing X-Frame-Options | Medium |
| F6 | URL parameters referencing files and records (observed, not tested) | Medium |
| F7 | Server and technology information disclosed | Low |
| F8 | Missing X-Content-Type-Options | Low |
| F9 | Missing Strict-Transport-Security and Referrer-Policy | Low |
| F10 | Internal template comments left in page source | Low |
| F11 | Outdated page markup (HTML 4.01) | Low |

## Dashboard

An interactive dashboard presents the same findings in a working format: summary numbers, a severity chart, High / Medium / Low filters, a what-why-fix view for every finding, and an action plan.

*Live*: https://suruthi-1.github.io/FUTURE_CS_01/dashboard/
Source: dashboard/index.html (a single static page, no installation needed; open it in any browser)

*Designed for*: an example small web agency that maintains client websites and needs security results in plain language. The agency is imagined for this exercise.

## How it helps the workflow:

- Overall risk is visible in seconds
- Filters put the urgent High findings first
- Each finding opens to what it is, why it matters and the fix, so explanations do not have to be rewritten for each client
- The action plan turns findings straight into tasks

## Key tool results

**Nmap service scan** (`evidence/nmap_service_scan.txt`)
- Only one of the 1,000 most common ports is open: `80/tcp` (HTTP), running `Microsoft IIS httpd 8.5` on Windows.
- The other 999 ports did not respond (filtered). A small exposed surface is a positive point.

**Nmap header check** (`evidence/nmap_headers.txt`)
- Port 443 (HTTPS) is filtered, so no secure connection is available.
- Response headers seen: `Cache-Control`, `Content-Type`, `Server`, `Set-Cookie`, `X-Powered-By`, `Date`, `Connection`, `Content-Length`. No security headers were present.

## Repository structure

```
├── README.md
├── LICENSE
├── report/
│   └── Vulnerability_Assessment_Report.pdf
└── evidence/
    ├── response_headers.txt
    ├── nmap_service_scan.txt
    ├── nmap_headers.txt
    └── screenshots/
        ├── 01_no_https_warning.png
        ├── 02_homepage_not_secure.png
        ├── 03_request_general_http_200.png
        └── 04_nmap_scan.png
```

## Limitations

- The server returned HTTP 500 to a header-only (HEAD) curl request, while the browser's normal request returned 200 OK. The header findings were the same in both and were also confirmed by Nmap.
- The test site was intermittently unreachable during the assessment.
- OWASP ZAP passive scanning was not performed.
- This is a point-in-time passive review, not a full penetration test.

## Ethics and disclaimer

This work was done for learning purposes on a site that invites security testing. Session cookie values in the evidence have been redacted. Do not use these techniques on systems you do not own or have written permission to test.

## License

This project is released under the [MIT License](LICENSE). Copyright (c) 2026 Suruthi D.
