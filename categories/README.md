# OWASP Juice Shop — Top 10:2025, per-category writeups (CLI)

Each file documents one category: the vulnerability, the **exact commands**, the **tool** used, the live result, and a **genuine screenshot** of the command running in a real `conhost.exe` terminal.

- **Start here:** [SETUP.md](SETUP.md) — target, score board, and attacker-tool setup (shared by every writeup)
- **Target:** OWASP Juice Shop v20.5.0 (Docker) @ `http://localhost:3000`
- **Attacker box:** WSL Ubuntu 26.04
- **Tools:** `sqlmap` · `ffuf` · `curl` · `python3` · `base64`
- **Status:** 14 / 118 challenges solved (confirmed via `/api/Challenges`)

Each writeup follows the same structure: **Background → Prerequisites → Reconnaissance (how you find it) → Exploitation (step-by-step, with real command output) → Proof → Root cause → Impact → Remediation → References**.

| # | Category | Tool | Writeup |
|---|----------|------|---------|
| A01 | Broken Access Control | `curl` | [A01-broken-access-control.md](A01-broken-access-control.md) |
| A02 | Security Misconfiguration | `curl` | [A02-security-misconfiguration.md](A02-security-misconfiguration.md) |
| A03 | Software Supply Chain Failures | `curl` | [A03-software-supply-chain-failures.md](A03-software-supply-chain-failures.md) |
| A04 | Cryptographic Failures | `python3` | [A04-cryptographic-failures.md](A04-cryptographic-failures.md) |
| A05 | Injection | `sqlmap` | [A05-injection.md](A05-injection.md) |
| A06 | Insecure Design | `curl` | [A06-insecure-design.md](A06-insecure-design.md) |
| A07 | Authentication Failures | `ffuf` | [A07-authentication-failures.md](A07-authentication-failures.md) |
| A08 | Software/Data Integrity Failures | `base64`+`curl` | [A08-data-integrity-failures.md](A08-data-integrity-failures.md) |
| A09 | Security Logging & Alerting Failures | `curl` | [A09-logging-alerting-failures.md](A09-logging-alerting-failures.md) |
| A10 | Mishandling of Exceptional Conditions | `curl` | [A10-exceptional-conditions.md](A10-exceptional-conditions.md) |

**Mapping note:** Juice Shop's own challenge tags target the 2021/2017 lists. A03, A09, and A10 are mapped to the 2025 list as best-fit; the rest are exact. All screenshots live in [`../screenshots/`](../screenshots/).
