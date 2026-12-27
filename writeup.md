# OWASP Juice Shop — OWASP Top 10:2025 Walkthrough

A hands-on walkthrough mapping each **OWASP Top 10:2025** category to one or more
OWASP Juice Shop challenges, each one **actually exploited against a live instance** with the
resulting **real screenshot** saved in `screenshots/`.

- **Target:** OWASP Juice Shop **v20.5.0** (official Docker image `bkimminich/juice-shop`), on `http://localhost:3000`.
- **Result:** 13 hacking challenges solved (see `screenshots/scoreboard.png`).

> **Two editions of this project:**
> - **Browser edition** — `report.html`, screenshots `aNN-*.png` (e.g. `a05-sqli-login.png`), driven through a real Chromium browser.
> - **CLI toolkit edition** — `report-cli.html`, screenshots `aNN-cli.png`: real terminal captures using **sqlmap** (dump + crack), **ffuf** (brute force), **curl**, and a `base64`/`curl` `alg:none` JWT forge, run from WSL Ubuntu. 14 challenges confirmed solved via the `/api/Challenges` endpoint.

---

## How these screenshots were produced (methodology)

The exploitation was driven through a **real Chromium browser** (automated with Playwright) hitting
the live application exactly as a human operator would — same URLs, same forms, same requests —
and each screenshot is the genuine browser view at the moment of the exploit. A few steps that have
no browser screen of their own (hash cracking, the brute-force loop, the forged-JWT request) are shown
as **evidence panels built only from live data captured from the target** (real hashes, real HTTP
status codes, real responses). CLI was used only where a step isn't a browser action.

> **Lab note.** The intended attacker box was the **Parrot OS** VM. The automated run instead used a
> Docker instance on the Windows host, because an agent has no way to drive a VM's GUI or mouse — the
> app is byte-for-byte identical, so the findings are unchanged. The per-category steps below are
> written so you can reproduce every one by hand in the VM with Firefox + Burp Suite.

---

## ⚠️ Mapping note (read this first)

Juice Shop's built-in challenge tags were written for the OWASP Top 10 **2021/2017** lists.
The **2025** list renames and adds categories, so a few of them (A03, A09, A10) don't
map to a single dedicated challenge. Where that happens, this writeup maps the 2025 category to the
**closest-fit** challenge(s) and says so. That is expected for a list this new.

| 2025 Category | Juice Shop challenge(s) used | Fit | Screenshot |
|---|---|---|---|
| A01 Broken Access Control | View Basket (IDOR/BOLA), Admin Section | ✅ | `a01-basket-idor.png`, `a01-admin-section.png` |
| A02 Security Misconfiguration | Exposed `/ftp`, Confidential Document | ✅ | `a02-ftp-listing.png`, `a02-confidential-doc.png` |
| A03 Software Supply Chain Failures | Forgotten Developer Backup → leaked `package.json.bak` | ◑ best-fit | `a03-packagejson-bak.png`, `a03-vulnerable-library-report.png` |
| A04 Cryptographic Failures | Unsalted MD5 password hash cracked | ✅ | `a04-md5-cracked.png` |
| A05 Injection | Login Admin (SQLi), User Credentials (UNION), DOM XSS | ✅ | `a05-sqli-login.png`, `a05-sqli-union-users.png`, `a05-dom-xss.png` |
| A06 Insecure Design | Reset Jim's Password via security question | ✅ | `a06-security-question-reset.png` |
| A07 Authentication Failures | Password Strength + online brute force (no lockout) | ✅ | `a07-bruteforce.png` |
| A08 Software or Data Integrity Failures | Unsigned JWT (`alg:none`) | ✅ | `a08-jwt-forged.png` |
| A09 Security Logging & Alerting Failures | Exposed server logs `/support/logs` + no alerting | ◑ best-fit | `a09-server-logs.png` |
| A10 Mishandling of Exceptional Conditions | Error Handling (verbose stack trace) | ◑ best-fit | `a10-error-stacktrace.png` |

---

## 0. Setup

### 0.1 Run the target

```bash
docker run --rm -d -p 3000:3000 --name juice-shop bkimminich/juice-shop
# wait for HTTP 200, then browse http://localhost:3000
```

> To reproduce inside the Parrot VM: run the same command in the VM and browse `http://localhost:3000`.
> Node fallback: `git clone --depth 1 https://github.com/juice-shop/juice-shop.git && cd juice-shop && npm i && npm start`.

### 0.2 Score Board (tracks every challenge)

Browse to **`http://localhost:3000/#/score-board`**. Each challenge flips to solved here — this is the
proof-of-work overview. 📸 `screenshots/scoreboard.png`

### 0.3 Burp Suite (for manual reproduction)

Launch Burp → **Proxy → Intercept → Open Browser** (embedded browser already trusts Burp's CA). Send
interesting requests to **Repeater** (`Ctrl+R`) and **Intruder** (`Ctrl+I`).

---

## A01 — Broken Access Control
**What it is:** Users act outside their intended permissions — reading/modifying other users' data or reaching admin-only areas.

### Primary: View another user's basket (IDOR / BOLA)
**Tool:** Burp Suite (Repeater) — or automated browser request.

1. Log in, add an item to the basket.
2. The basket loads via `GET /rest/basket/<id>`. Change the basket id (stored in `sessionStorage.bid`,
   or the request path in Burp) to a **neighbouring user's id**.
3. The app renders **another user's basket** — no ownership check. Juice Shop flags the
   *View Basket* challenge.

📸 `screenshots/a01-basket-idor.png` — basket loaded for a tampered id; "You successfully solved a challenge: View Basket".

### Secondary: Access the administration section
**Tool:** Browser (with an admin token from A05).

1. As admin, browse to **`http://localhost:3000/#/administration`** → the admin panel (registered users,
   feedback) loads. *Admin Section* challenge solved.

📸 `screenshots/a01-admin-section.png` — admin panel listing all registered users.

---

## A02 — Security Misconfiguration
**What it is:** Insecure defaults, exposed directories/files, missing hardening.

1. Browse to **`http://localhost:3000/ftp/`** → the server returns a **directory listing** of internal
   files (`acquisitions.md`, `coupons_2013.md.bak`, `package.json.bak`, `incident-support.kdbx`, …).
2. Open **`http://localhost:3000/ftp/acquisitions.md`** → a **confidential internal document**.
   *Confidential Document* challenge solved.

📸 `screenshots/a02-ftp-listing.png` — exposed `/ftp` directory.
📸 `screenshots/a02-confidential-doc.png` — confidential document.

---

## A03 — Software Supply Chain Failures
**What it is (new in 2025):** Risk from third-party components — vulnerable, outdated, or malicious
(typosquatted) dependencies, and weak build/dependency integrity.

> **Best-fit mapping.** Juice Shop models this as *expose the dependency manifest, then report*.

1. The `.md/.pdf` download filter on `/ftp` is bypassed with a **Poison Null Byte** to read a backup:
   **`http://localhost:3000/ftp/package.json.bak%2500.md`** → leaks the full backend **dependency
   manifest**. *Forgotten Developer Backup* / *Poison Null Byte* challenges solved.
2. Review the dependency list for known-vulnerable/outdated packages, then **report** it via
   **Contact Us** (`/#/contact`).

📸 `screenshots/a03-packagejson-bak.png` — leaked `package.json.bak` dependency manifest.
📸 `screenshots/a03-vulnerable-library-report.png` — vulnerable-dependency report filed via Contact Us.

---

## A04 — Cryptographic Failures
**What it is:** Weak/missing cryptography — passwords stored as **unsalted MD5**.

1. Dump the Users table via the UNION SQLi (A05) → the `password` column is an **unsalted MD5** hash,
   e.g. admin's `0192023a7bbd73250516f069df18b500`.
2. Crack it (hashcat `-m 0`, or an online lookup): recovers **`admin123`** instantly. Verified:
   `MD5("admin123")` equals the dumped hash, and the password logs into the app.

📸 `screenshots/a04-md5-cracked.png` — hash → plaintext, locally verified and confirmed in-app.

> Unsalted MD5 is fast and broken: offline cracking and rainbow-table lookup are trivial, and equal
> passwords produce equal hashes.

---

## A05 — Injection
**What it is:** Untrusted input interpreted as query/code — SQL and XSS.

### A05.1 — SQLi login bypass
Login **Email** field → `admin@juice-sh.op'--` (password anything) → logged straight in **as admin**.
*Login Admin* challenge solved.
📸 `screenshots/a05-sqli-login.png` — payload in the email field; multiple solved-challenge banners.

### A05.2 — UNION SQLi credential dump
`GET /rest/products/search?q=` is injectable. The Products table has **10 columns** in v20.5.0, so:
```
/rest/products/search?q=qwert'))%20UNION%20SELECT%20id,email,password,'4','5','6','7','8','9','10'%20FROM%20Users--
```
returns **every user's email + MD5 hash**. *User Credentials* challenge solved (feeds A04).
📸 `screenshots/a05-sqli-union-users.png` — JSON response with all 25 users' emails and hashes.

### A05.3 — DOM XSS
Search for `<iframe src="javascript:alert(\`xss\`)">` → the payload executes. *DOM XSS* challenge solved.
📸 `screenshots/a05-dom-xss.png` — injected iframe + solved banner.

---

## A06 — Insecure Design
**What it is:** The flaw is in the *design* — recovery that trusts a publicly guessable answer.

1. Login → **Forgot your password?** → email `jim@juice-sh.op`.
2. Security question *"Your eldest sibling's middle name?"* → Jim = James T. Kirk → brother George
   **Samuel** Kirk → answer **`Samuel`**.
3. Set a new password → account taken over. *Reset Jim's Password* challenge solved.

📸 `screenshots/a06-security-question-reset.png` — "Your password was successfully changed" + solved banner.

---

## A07 — Authentication Failures
**What it is:** Weak credentials and no brute-force protection / lockout.

1. Replay `POST /rest/user/login` for `admin@juice-sh.op` with a password list (Burp Intruder manually,
   or an automated request loop).
2. Wrong passwords return **HTTP 401**; `admin123` returns **HTTP 200 + a token**. The server never
   rate-limits or locks the account. *Password Strength* challenge solved.

📸 `screenshots/a07-bruteforce.png` — live responses: 8× 401, then 200 for `admin123`, no lockout.

---

## A08 — Software or Data Integrity Failures
**What it is:** Trusting data whose integrity isn't verified — an **unsigned, tampered JWT**.

1. Forge a token with header `{"alg":"none"}`, a payload impersonating `jwtn3d@juice-sh.op`, and an
   **empty signature** (`header.payload.`).
2. Send it in `Authorization: Bearer …` → the server **accepts it without verifying the signature**
   (HTTP 200). *Unsigned JWT* challenge solved.

📸 `screenshots/a08-jwt-forged.png` — forged `alg:none` token and the accepting response.

---

## A09 — Security Logging and Alerting Failures
**What it is:** Logs missing/unprotected, or nobody is alerted — attacks go unnoticed.

### 1) Logs are exposed
Browse to **`http://localhost:3000/support/logs`** → a **directory of server log files**
(`access.log.*`, `audit.json`) is publicly readable. *Access Log* challenge.
📸 `screenshots/a09-server-logs.png` — exposed logs listing.

### 2) No alerting during the engagement
The SQLi (A05), brute force (A07) and JWT forgery (A08) all succeeded with **no lockout, no alert, no
block**. That absence *is* the alerting failure.

---

## A10 — Mishandling of Exceptional Conditions
**What it is (new in 2025):** Unexpected input triggers unhandled exceptions and verbose errors that leak internals.

1. Send malformed input, e.g. `GET /rest/products/search?q=test'))` (broken SQL), or a wrong UNION
   column count, or `?q[]=1`.
2. The server returns **HTTP 500** with a **verbose error** — `SQLITE_ERROR: near "))%": syntax error`
   plus the framework banner (`Express ^4.22.1`) — neither graceful nor consistent. *Error Handling* solved.

📸 `screenshots/a10-error-stacktrace.png` — verbose SQLite/Express error page.

---

## Appendix — screenshot index

| File | Shows |
|---|---|
| `scoreboard.png` | Score Board — 13 challenges solved |
| `a01-basket-idor.png` | IDOR: another user's basket |
| `a01-admin-section.png` | Admin panel |
| `a02-ftp-listing.png` | Exposed `/ftp` directory |
| `a02-confidential-doc.png` | Confidential document |
| `a03-packagejson-bak.png` | Leaked `package.json.bak` manifest |
| `a03-vulnerable-library-report.png` | Vulnerable-dependency report filed |
| `a04-md5-cracked.png` | Cracked unsalted MD5 → `admin123` |
| `a05-sqli-login.png` | SQLi login bypass |
| `a05-sqli-union-users.png` | UNION dump of all credentials |
| `a05-dom-xss.png` | DOM XSS alert |
| `a06-security-question-reset.png` | Security-question password reset |
| `a07-bruteforce.png` | Online brute force, no lockout |
| `a08-jwt-forged.png` | Forged `alg:none` JWT accepted |
| `a09-server-logs.png` | Exposed server logs |
| `a10-error-stacktrace.png` | Verbose stack trace |

---

*Authorized lab exercise against a local OWASP Juice Shop instance only.*
