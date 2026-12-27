# OWASP Juice Shop — Top 10:2025 (CLI toolkit edition)

Hands-on exploitation of OWASP Juice Shop mapped to the **OWASP Top 10:2025**, solved from the command line. Each category has a step-by-step writeup with the exact commands, the tool used, real terminal output, and a genuine screenshot of the command running in a real `conhost.exe` terminal.

- **Start here:** [categories/SETUP.md](categories/SETUP.md) — target, score board, and attacker-tool setup
- **Target:** OWASP Juice Shop v20.5.0 (Docker) @ `http://localhost:3000`
- **Attacker box:** WSL Ubuntu 26.04
- **Tools:** `sqlmap` · `ffuf` · `curl` · `python3` · `base64`
- **Status:** 14 / 118 challenges solved (confirmed via `/api/Challenges`)

## Per-category writeups
| # | Category | Tool | Writeup |
|---|----------|------|---------|
| A01 | Broken Access Control | `curl` | [A01 — Broken Access Control](categories/A01-broken-access-control.md) |
| A02 | Security Misconfiguration | `curl` | [A02 — Security Misconfiguration](categories/A02-security-misconfiguration.md) |
| A03 | Software Supply Chain Failures | `curl` | [A03 — Software Supply Chain Failures](categories/A03-software-supply-chain-failures.md) |
| A04 | Cryptographic Failures | `python3` | [A04 — Cryptographic Failures](categories/A04-cryptographic-failures.md) |
| A05 | Injection | `sqlmap` | [A05 — Injection](categories/A05-injection.md) |
| A06 | Insecure Design | `curl` | [A06 — Insecure Design](categories/A06-insecure-design.md) |
| A07 | Authentication Failures | `ffuf` | [A07 — Authentication Failures](categories/A07-authentication-failures.md) |
| A08 | Software/Data Integrity Failures | `base64`+`curl` | [A08 — Data Integrity Failures](categories/A08-data-integrity-failures.md) |
| A09 | Security Logging & Alerting Failures | `curl` | [A09 — Logging & Alerting Failures](categories/A09-logging-alerting-failures.md) |
| A10 | Mishandling of Exceptional Conditions | `curl` | [A10 — Exceptional Conditions](categories/A10-exceptional-conditions.md) |

Each writeup follows the same structure: **Background → Prerequisites → Reconnaissance (how you find it) → Exploitation (step-by-step, with real command output) → Proof → Root cause → Impact → Remediation → References**.

## Reports & evidence
- [writeup.md](writeup.md) — full narrative walkthrough (browser edition)
- [report.html](report.html) — polished browser-edition report *(download and open locally; GitHub displays HTML as source, not a rendered page)*
- [report-cli.html](report-cli.html) — CLI-edition report
- [screenshots/](screenshots/) — genuine terminal + browser captures
- [transcripts/](transcripts/) — raw tool output

**Mapping note:** Juice Shop's own challenge tags target the 2021/2017 lists. A03, A09, and A10 are mapped to the 2025 list as best-fit; the rest are exact.
