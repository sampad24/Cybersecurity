# DVWA Vulnerability Assessment Report

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Target](https://img.shields.io/badge/target-DVWA%20v1.10-blue)
![Tool](https://img.shields.io/badge/tool-Burp%20Suite-orange)
![Type](https://img.shields.io/badge/type-Manual%20Web%20App%20Testing-red)

**Author:** Sampad Mukherjee
**Testing window:** November 2026
**Target:** Damn Vulnerable Web Application (DVWA) v1.10 "Development"
**Environment:** TryHackMe-hosted lab VM

---

## About this report

This repository documents a hands-on vulnerability assessment of **DVWA (Damn Vulnerable Web Application)**, performed as part of my practical cybersecurity training. DVWA is a deliberately insecure PHP/MySQL web application built for learning offensive and defensive web security concepts, and it's commonly used to practice the OWASP Top 10 categories in a safe, legal environment.

Every finding below was manually reproduced, captured with Burp Suite and/or browser DevTools, and documented with evidence. Three DVWA modules (File Inclusion, Insecure CAPTCHA, Security Misconfiguration) were **not** tested in this round and are explicitly called out as out of scope rather than padded with guesses — see [Scope](#scope-and-environment) and [Next Steps](#next-steps).

## Table of Contents

- [Executive Summary](#executive-summary)
- [Scope and Environment](#scope-and-environment)
- [Methodology](#methodology)
- [Risk Rating](#risk-rating)
- [Summary of Findings](#summary-of-findings)
- [Detailed Findings](#detailed-findings)
- [Remediation Roadmap](#remediation-roadmap)
- [Lessons Learned](#lessons-learned)
- [Next Steps](#next-steps)
- [Conclusion](#conclusion)
- [Disclaimer](#disclaimer)

---

## Executive Summary

This assessment covers **10 confirmed vulnerabilities** across DVWA's Injection, Authentication, and Cross-Site Scripting modules, found through manual testing with Burp Suite (Proxy, Repeater, Intruder) and browser Developer Tools. No automated vulnerability scanners were used — every finding below was triggered and captured by hand.

Of the 10 findings, **3 are rated Critical**, **4 High**, and **3 Medium**. The most serious issues are classic **SQL Injection** (both error-based/UNION and blind), and **OS Command Injection**, each of which gives an attacker direct access to the underlying database or server shell with a single unsanitised parameter. Several authentication weaknesses (no account lockout, predictable session IDs) and all three XSS variants (stored, reflected, DOM-based) were also confirmed. A CSRF flaw in the password-change function rounds out the set.

Nearly all testing was carried out at **DVWA's "Low" security level**, with Weak Session IDs also confirmed at "Medium." Testing at Medium and High for the remaining modules, along with the three modules left out of this round, is noted under [Next Steps](#next-steps) for a follow-up pass.

## Scope and Environment

| Item | Detail |
|---|---|
| Target application | DVWA v1.10 "Development" |
| Hosting | TryHackMe-hosted lab VM, reached over the TryHackMe browser-based AttackBox |
| Target address | Assigned per session by the lab platform (observed as `127.0.0.1:42001`, `10.49.158.198`, and `192.168.100.190` across different connections — this is expected behaviour for TryHackMe-deployed machines, not a configuration issue) |
| Attacker machine | TryHackMe AttackBox (Kali Linux, browser-delivered) |
| Authentication | Default DVWA credentials (`admin` / `password`) |
| Security levels tested | Low (primary); Medium for Weak Session IDs |
| In scope | SQL Injection, SQL Injection (Blind), Command Injection, File Upload, Brute Force, Weak Session IDs, XSS (Stored), XSS (Reflected), XSS (DOM) and CSRF modules |
| Out of scope (this round) | File Inclusion, Insecure CAPTCHA, Security Misconfiguration, CSP Bypass, JavaScript challenges |
| Authorisation | Testing performed only against the authorised, isolated TryHackMe lab instance. No other systems were targeted. |

## Methodology

1. **Reconnaissance and mapping** — browsed every in-scope DVWA module with Burp Suite's Proxy running, to see each page's parameters, request method and default behaviour before touching anything.
2. **Baseline testing** — submitted normal, expected input first (a numeric ID, a valid IP, a plain name) to establish what a "clean" response looks like, before introducing payloads.
3. **Manual payload testing** — crafted and submitted injection payloads by hand for each module (SQL metacharacters, shell separators, script tags, forged requests), rather than running an automated scanner.
4. **Confirmation with Burp Suite** — used **Repeater** to replay and tweak individual requests, and **Intruder** for the brute-force attack against the login form.
5. **DOM inspection** — for the DOM-based XSS finding, used the browser's **Inspector/Console** to find exactly where the unsanitised value was written into the page.
6. **Evidence capture** — screenshotted the actual application response for every confirmed finding (included inline under each finding below), rather than writing up results from memory afterwards.

**Tools used:** Burp Suite (Proxy, Repeater, Intruder), the TryHackMe AttackBox's Firefox/Chromium browser, and built-in browser DevTools. No automated scanners (sqlmap, Hydra, etc.) were used in this round — every result below was produced by hand.

## Risk Rating

Severity follows CVSS v3.1 base scoring bands:

| Rating | CVSS range | Meaning |
|---|---|---|
| **Critical** | 9.0 – 10.0 | Remote compromise or full data exposure with little effort |
| **High** | 7.0 – 8.9 | Serious impact, exploitable with moderate effort |
| **Medium** | 4.0 – 6.9 | Limited impact, or needs specific conditions / user interaction |
| **Low** | 0.1 – 3.9 | Minor weakness or hardening gap |

## Summary of Findings

| ID | Finding | OWASP Top 10 (2021) | CVSS (indicative) | Severity |
|---|---|---|---|---|
| F-01 | SQL Injection (error-based / UNION) | A03: Injection | 9.8 | 🔴 Critical |
| F-02 | SQL Injection (Blind) | A03: Injection | 9.8 | 🔴 Critical |
| F-03 | OS Command Injection | A03: Injection | 9.8 | 🔴 Critical |
| F-04 | Unrestricted File Upload | A04/A05: Insecure Design / Misconfiguration | 8.8 | 🟠 High |
| F-05 | Brute Force / No Account Lockout | A07: Identification & Authentication Failures | 7.5 | 🟠 High |
| F-06 | Weak / Predictable Session IDs | A07: Identification & Authentication Failures | 7.5 | 🟠 High |
| F-07 | Stored Cross-Site Scripting | A03: Injection | 7.4 | 🟠 High |
| F-08 | Reflected Cross-Site Scripting | A03: Injection | 6.1 | 🟡 Medium |
| F-09 | DOM-Based Cross-Site Scripting | A03: Injection | 6.1 | 🟡 Medium |
| F-10 | Cross-Site Request Forgery (CSRF) | A01: Broken Access Control | 6.5 | 🟡 Medium |

---

## Detailed Findings

### F-01: SQL Injection (error-based / UNION) — 🔴 Critical

**Module:** SQL Injection | **Parameter:** `id` | **Security level:** Low

**Description:** The `id` parameter on the SQL Injection page is concatenated directly into a SQL query with no parameterisation or escaping, so its structure can be changed by the attacker's input.

**Steps to reproduce:**
1. Submitted a normal numeric ID (`1`) and confirmed the baseline response (a single user's first name and surname).
2. Submitted a single quote (`'`) and got a SQL syntax error back, confirming the input reaches the query unescaped.
3. Determined the query returns two columns, then used `1' UNION SELECT user, password FROM users-- -` to pull data from the `users` table instead of the intended table.

**Evidence:**

![UNION-based SQL injection dumping the DVWA users table](assets/sqli-union-dump-users.png)

The query returned all six DVWA accounts in one response — `admin`, `gordonb`, `1337`, `pablo`, `smithy`, and a second `admin`-named entry — each with its raw MD5 password hash in the "surname" field. I didn't crack the hashes offline as part of this assessment, but since they're unsalted MD5 they're crackable in seconds with a tool like hashcat or an online lookup — that's noted as a follow-on step, not claimed as done here.

**Impact:** Full read access to the application's database, including every username and password hash. With the DB account's actual privileges, this often extends to writing files or running further queries.

**Remediation:** Use parameterised queries / prepared statements everywhere user input reaches SQL. Apply least-privilege to the database account the app uses, validate that `id` is numeric before it ever reaches the query, and turn off verbose SQL errors in production.

**References:** OWASP SQL Injection Prevention Cheat Sheet · CWE-89

---

### F-02: SQL Injection (Blind) — 🔴 Critical

**Module:** SQL Injection (Blind) | **Security level:** Low

**Description:** This page doesn't print query results or database errors back to the user, but its response text still changes depending on whether the injected condition is true or false — enough to extract data one bit at a time.

**Steps to reproduce:**
1. Submitted a condition known to be true for an existing row (`1' AND '1'='1`) and got back the normal "User ID exists" style response.
2. Submitted a condition that evaluates to false (`1' AND '1'='2`) and the application instead returned **"User ID is MISSING from the database."**

**Evidence:**

![Blind SQL injection — false-condition response](assets/sqli-blind-false-condition.png)

That true/false gap is the entire primitive: by substituting conditions such as `1' AND SUBSTRING(database(),1,1)='d'-- -` and watching which response comes back, the database name (and anything else) can be read out character by character. I confirmed the boolean difference shown above; I didn't run a full automated extraction (e.g. with sqlmap) in this round, since the goal here was to confirm the vulnerability existed, not to fully dump the database a second time.

**Impact:** Same end result as classic SQL injection — complete database read access — just slower to extract manually, and trivial to automate.

**Remediation:** Identical to F-01: parameterised queries remove the root cause entirely. Rate limiting and alerting on repeated, near-identical queries from one client also helps catch blind extraction attempts in progress.

**References:** CWE-89

---

### F-03: OS Command Injection — 🔴 Critical

**Module:** Command Injection | **Parameter:** `ip` | **Security level:** Low

**Description:** The "ping a device" feature builds a shell command from the submitted IP address without sanitising shell metacharacters, so a `;` lets an attacker chain an arbitrary second command onto the intended `ping`.

**Steps to reproduce:**
1. Submitted `127.0.0.1` and got back a normal 4-packet ping result.
2. Submitted `127.0.0.1; cat /etc/passwd`, chaining a second command after the legitimate ping.

**Evidence:**

![OS command injection returning /etc/passwd](assets/command-injection-etc-passwd.png)

The response shows the full ping output *followed by the complete contents of `/etc/passwd`* — every system account from `root` down to the DVWA/MySQL service accounts. This confirms arbitrary command execution as whatever user the web server runs as, since `cat` ran and its output was returned.

**Impact:** Arbitrary OS command execution on the server. In a real deployment this is a direct path to full server compromise and lateral movement into the rest of the network.

**Remediation:** Avoid building shell commands from user input entirely — use a language-native function to resolve/ping the host instead of calling out to a shell. Where a shell call is unavoidable, validate the input against a strict IP-address format allow-list and pass arguments as an array rather than a concatenated string, and run the web server process with minimal OS privileges.

**References:** OWASP OS Command Injection Defense Cheat Sheet · CWE-78

---

### F-04: Unrestricted File Upload — 🟠 High

**Module:** File Upload | **Security level:** Low

**Description:** The file upload feature accepts whatever file is submitted with no server-side check on its extension or content, and stores it under a web-accessible path.

**Steps to reproduce:**
1. Prepared a PHP web shell renamed with a trailing image-style extension (`shell.php.jpg`).
2. Submitted it through the upload form with no modification to the request.

**Evidence:**

![File upload accepted with no validation](assets/file-upload-bypass-success.png)

The application accepted the file outright and confirmed it at `../../hackable/uploads/shell.php.jpg` — there was no extension allow-list, no MIME-type check, and no content inspection at this security level. (The "PHP module GD is not installed" line above it is just a thumbnail-generation warning and unrelated to the upload succeeding.) I confirmed the upload itself bypassed all validation; browsing to the uploaded file to confirm code execution is the natural next step and is called out in [Next Steps](#next-steps) rather than claimed here.

**Impact:** If the uploaded file is reachable and the server executes `.php` content from the uploads directory — which DVWA's default configuration does — this becomes remote code execution and a persistent foothold on the host.

**Remediation:** Validate uploads against an extension *and* content allow-list (check the actual file signature/magic bytes, not just the name), rename files on upload so the attacker doesn't control the stored filename, store uploads outside the web root or in object storage, and disable script execution in whatever directory uploads do land in.

**References:** OWASP File Upload Cheat Sheet · CWE-434

---

### F-05: Brute Force / No Account Lockout — 🟠 High

**Module:** Brute Force | **Security level:** Low

**Description:** The login form has no rate limiting, CAPTCHA, or account lockout, so credentials can be guessed at whatever speed the attacker's tooling allows.

**Steps to reproduce:**
1. Captured a login POST request in Burp Suite and sent it to **Intruder**.
2. Set a cluster-bomb attack with a small username list and a small password list across the two parameters.
3. Launched the attack and compared response lengths across all 200-OK results.

**Evidence:**

![Burp Intruder brute-force results, one row with a different response length](assets/brute-force-intruder-results.png)

Every request returned HTTP 200, so the status code alone doesn't give away success — but request **#11** (`admin` / `password`) came back with a response length of **5082 bytes**, versus **5038–5039 bytes** for every failed attempt around it. That length difference is the login succeeding and the app returning the post-login page instead of the login form again.

**Impact:** Any account, including `admin`, can be taken over purely by guessing, since nothing slows or blocks repeated failed attempts.

**Remediation:** Add rate limiting and a temporary lockout after a handful of failed attempts, require multi-factor authentication for privileged accounts, enforce a stronger password policy, and alert on failed-login spikes from a single source.

**References:** OWASP Authentication Cheat Sheet · CWE-307

---

### F-06: Weak / Predictable Session IDs — 🟠 High

**Module:** Weak Session IDs | **Security level:** Medium

**Description:** The `dvwaSession` cookie is generated predictably rather than with a cryptographically secure random source, and at Medium level it's simply a Unix timestamp.

**Steps to reproduce:**
1. Clicked "Generate" to get a fresh `dvwaSession` cookie and opened the browser's Storage/Cookies panel to inspect it.

**Evidence:**

![dvwaSession cookie value exposed as a Unix timestamp](assets/weak-session-id-cookie.png)

The captured cookie value was **`1752751387`** — which is a Unix timestamp, and matches the **"Last Accessed: Thu, 17 Jul 2025 11:23:07 GMT"** shown in the same panel. In other words, the session ID *is* the server's clock at the moment it was issued, so a nearby or repeated value is trivially guessable. The same panel also shows all three cookies (`dvwaSession`, `PHPSESSID`, `security`) set with `HttpOnly: false` and `Secure: false` — meaning they're also readable from JavaScript and sent over plain HTTP, compounding the problem.

**Impact:** An attacker who can narrow down roughly when a victim's session was created can guess or brute-force the exact session ID and hijack that session — and even without that, the missing `HttpOnly`/`Secure` flags mean an XSS bug anywhere on the site (see F-07–F-09) can steal the cookie directly.

**Remediation:** Generate session identifiers with a cryptographically secure random generator, long enough to resist guessing, and set `Secure`, `HttpOnly`, and `SameSite` on every session cookie.

**References:** CWE-330 · CWE-384

---

### F-07: Stored Cross-Site Scripting — 🟠 High

**Module:** XSS (Stored) | **Parameters:** `txtName`, `mtxMessage` | **Security level:** Low

**Description:** The guestbook saves whatever is submitted in the name and message fields and renders it back to every visitor without encoding it, so a script in either field runs for anyone who views the page.

**Steps to reproduce:**
1. Submitted a guestbook entry with a script payload in the **Name** field.
2. Reloaded the guestbook page.

**Evidence:**

![Stored XSS payload executing on page load](assets/stored-xss-alert.png)

The payload fired immediately on reload, no further interaction needed — the alert box confirms JavaScript executed in the context of the DVWA origin. Because this is the *stored* variant, it fires again for every single visitor who views the guestbook from then on, not just the attacker.

**Impact:** Persistent script execution for every user who views the affected page — session/cookie theft (especially given F-06's missing `HttpOnly` flag), credential phishing via injected forms, defacement, or drive-by delivery of further exploits.

**Remediation:** Encode output based on context (HTML-entity encode anything rendered into HTML body text), run rich input through a vetted sanitisation library if any formatting needs to be preserved, add a strict Content-Security-Policy, and mark session cookies `HttpOnly`.

**References:** OWASP XSS Prevention Cheat Sheet · CWE-79

---

### F-08: Reflected Cross-Site Scripting — 🟡 Medium

**Module:** XSS (Reflected) | **Parameter:** `name` | **Security level:** Low

**Description:** The `name` parameter on the reflected XSS page is echoed straight back into the response with no output encoding.

**Steps to reproduce:**
1. Submitted a script payload as the `name` value.

**Evidence:**

![Reflected XSS payload executing](assets/reflected-xss-alert.png)

The script executed immediately, confirming the parameter is reflected unescaped. Unlike the stored variant, this only fires for whoever follows a link containing the payload — it needs to be delivered (a crafted URL in a phishing message, for example), rather than firing for every visitor on its own.

**Impact:** Script execution in a victim's browser as soon as they open a link containing the payload — enough for session theft or on-page content manipulation targeted at one person at a time.

**Remediation:** Same as F-07 (contextual output encoding, CSP), plus input validation on the parameter itself where a free-text name field isn't actually needed.

**References:** CWE-79

---

### F-09: DOM-Based Cross-Site Scripting — 🟡 Medium

**Module:** XSS (DOM) | **Parameter:** `default` | **Security level:** Low

**Description:** Client-side JavaScript on the language-selector page writes the `default` URL parameter directly into the page's HTML, with no sanitisation happening in the browser.

**Steps to reproduce:**
1. Crafted a URL ending in `?default=English</select><img src=x onerror=alert('1');>`, closing the existing `<select>` early and adding an `<img>` tag with an `onerror` handler.
2. Opened the URL and inspected the live DOM with the browser's Inspector.

**Evidence:**

![DOM XSS — injected tag visible in the live DOM via DevTools](assets/dom-xss-devtools.png)

The alert fired, and the Inspector panel shows exactly why: the injected `<img src="x" onerror="alert('1');">` is sitting in the page's HTML as a sibling of the original `<select>` element, highlighted in the Elements tree. This is the actual client-side sink — the page's own JavaScript wrote the URL parameter into the DOM without sanitising it, so nothing on the server side ever saw this payload to filter it.

**Impact:** Functionally the same risk as reflected XSS (per-victim script execution via a crafted link), but harder to catch with server-side filtering or a WAF, since the vulnerable code path never touches the server.

**Remediation:** Avoid writing untrusted data into dangerous DOM sinks (`innerHTML`, `document.write`, and similar); use `textContent` or an equivalent safe API, encode untrusted values before insertion if HTML really is needed, and apply a Content-Security-Policy as a second layer of defence.

**References:** OWASP DOM-Based XSS Prevention Cheat Sheet

---

### F-10: Cross-Site Request Forgery (CSRF) — 🟡 Medium

**Module:** CSRF | **Security level:** Low

**Description:** The admin password-change function accepts the new password as GET parameters with no anti-CSRF token and no requirement to re-enter the current password, so the request can be reproduced from anywhere, as long as the victim's session cookie is sent along automatically.

**Steps to reproduce:**
1. Submitted a new password through the Change Password form while authenticated.

**Evidence:**

![CSRF — password change confirmed with no token required](assets/csrf-password-changed.png)

The application accepted the change and returned **"Password Changed."** with nothing beyond the logged-in session cookie required — no token, no re-authentication, no current-password confirmation. Because the whole request is just GET parameters, the same effect is achievable from a forged link or an auto-submitting form hosted on any other site, as long as the victim is logged into DVWA in the same browser.

**Impact:** An attacker who can get a logged-in admin to visit a crafted page can silently change that admin's password and lock them out, or take over the account.

**Remediation:** Use unpredictable, per-session anti-CSRF tokens validated server-side on every state-changing request, require the *current* password to change it, switch the endpoint to POST, and set `SameSite=Strict` (or at least `Lax`) on session cookies.

**References:** OWASP CSRF Prevention Cheat Sheet · CWE-352

---

## Remediation Roadmap

| Priority | Action | Fixes |
|---|---|---|
| **1 — Immediate** | Replace string-built SQL with parameterised queries; stop shelling out for the ping feature; validate and isolate file uploads | F-01, F-02, F-03, F-04 |
| **2 — Short term** | Add login rate limiting / lockout and MFA; switch session ID generation to a CSPRNG and set `HttpOnly`/`Secure`/`SameSite` | F-05, F-06 |
| **3 — Short term** | Context-aware output encoding everywhere user input is rendered; add a Content-Security-Policy; anti-CSRF tokens on all state-changing requests | F-07, F-08, F-09, F-10 |
| **4 — Ongoing** | Remove default credentials, harden server configuration, add secure-coding review to the development process | General hardening |

## Lessons Learned

The injection bugs (SQLi, blind SQLi, command injection) were the fastest to confirm — DVWA at Low level doesn't even try to hide what's happening, and the UNION-based dump in particular made it obvious just how much a single unescaped parameter can leak in one request. The brute-force module taught me more than I expected: every response came back `200 OK`, so I had to actually compare response *lengths* side by side in Intruder's results table to spot the one successful login — a good reminder that status codes alone don't tell the whole story.

Weak Session IDs was the one that took a second look to appreciate — the cookie value looked like a random number until I noticed it matched the "Last Accessed" timestamp almost exactly, at which point it stopped looking random at all. DOM-based XSS was the most conceptually different from the rest: there was no server response to inspect, so the only way to actually prove the vulnerability was to open DevTools and watch the payload land in the live DOM tree, rather than in a HTTP response body.

If I did this again, I'd capture a short Burp history export alongside the screenshots for each finding, since replaying a saved request is a cleaner way to demonstrate reproducibility than a static image alone.

## Next Steps

This was an intentionally scoped first pass. A follow-up assessment would:

- Test **File Inclusion**, **Insecure CAPTCHA**, and **Security Misconfiguration**, left out of this round.
- Re-test the confirmed findings above at **Medium** and **High** security levels to see which filters actually hold up and which are bypassable (e.g. DVWA's Medium SQLi filter is known to be defeatable via Burp Repeater even though the UI changes to a dropdown).
- Follow through on the File Upload finding by browsing to the uploaded file to confirm code execution rather than stopping at a successful upload.
- Capture a Burp Suite project file / request history alongside the screenshots for full reproducibility.

## Conclusion

Every vulnerability documented here comes down to the same root cause: user-controlled input reaching a sensitive sink (a SQL query, a shell command, a file write, or the page's own HTML) without being validated or escaped first. DVWA makes that pattern unusually easy to see, which is exactly why it's a good first target — the fixes for all ten findings are genuinely the same handful of principles (parameterise, encode, validate, isolate) applied in different places, which made the roadmap above a lot shorter to write than the findings list suggests.

This write-up is part of my hands-on practice as I work toward a career in penetration testing / application security.

## Disclaimer

All testing in this report was carried out against an intentionally vulnerable application in an isolated, authorised TryHackMe lab environment. No systems outside of that lab instance were targeted or tested.
