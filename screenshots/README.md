# Screenshots

Take each screenshot **inside the Parrot VM** while you solve the matching step, then save it
here with the **exact filename** below. Both `writeup.md` and `report.html` already point at these
names, so the images appear automatically once the files exist.

> Tip in Parrot/KDE: press **PrtSc** (Spectacle) to capture, or **Shift+PrtSc** for a region.
> Save as PNG with the exact name.

| Filename | What to capture |
|---|---|
| `scoreboard.png` | Score Board (`/#/score-board`) with solved challenges |
| `a01-basket-idor.png` | Burp Repeater — altered basket `id` returns another user's basket |
| `a01-admin-section.png` | Admin panel at `/#/administration` |
| `a02-ftp-listing.png` | Exposed `/ftp/` directory listing |
| `a02-confidential-doc.png` | Confidential document (`acquisitions.md`) opened |
| `a03-packagejson-bak.png` | Leaked `package.json.bak` dependency list |
| `a03-vulnerable-library-report.png` | Contact-Us report naming the vulnerable library |
| `a04-md5-cracked.png` | hashcat / CrackStation showing `...b500 : admin123` |
| `a05-sqli-login.png` | Logged in as admin via SQLi in the email field |
| `a05-sqli-union-users.png` | UNION response with emails + password hashes |
| `a05-dom-xss.png` | XSS alert box firing |
| `a06-security-question-reset.png` | Security-question password reset (Jim) |
| `a07-bruteforce.png` | Online brute force — 401s then 200 for `admin123`, no lockout |
| `a08-jwt-forged.png` | Forged `alg:none` JWT accepted by the server |
| `a09-server-logs.png` | Exposed `/support/logs` listing/contents |
| `a10-error-stacktrace.png` | Verbose stack trace in the Burp response |

PNG or JPG both work (the report falls back to a placeholder box until a file is present).
