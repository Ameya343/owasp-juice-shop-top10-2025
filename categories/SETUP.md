# Lab setup (shared prerequisites)

Every category writeup assumes this environment. Set it up once.

## 1. Target — OWASP Juice Shop (Docker, on the Windows host)
```powershell
# pull + run v20.5.0, published on localhost:3000
docker run --rm -d -p 3000:3000 --name juice-shop bkimminich/juice-shop:v20.5.0
# browse to http://localhost:3000 to confirm it's up
```
Check the version any time:
```bash
curl -s http://localhost:3000/rest/admin/application-version      # -> {"version":"20.5.0"}
```

## 2. Unlock the Score Board
Juice Shop hides its score board. Open DevTools (F12) → look at the Angular bundle / routes, or just browse directly to:
```
http://localhost:3000/#/score-board
```
Finding it solves the **Score Board** challenge and lets you watch the others flip to green as you solve them.

## 3. Attacker box — WSL Ubuntu 26.04
All CLI work runs from WSL, which reaches the host target over `localhost:3000` (or the WSL gateway `172.31.x.x`). `curl`, `python3`, and `base64` are built in. The two extra tools were installed **without root** under `~/cli-tools/`:

```bash
mkdir -p ~/cli-tools && cd ~/cli-tools

# sqlmap (A05 injection / A04 hash cracking)
git clone --depth 1 https://github.com/sqlmapproject/sqlmap sqlmap

# ffuf (A07 brute force) — static binary, no root needed
curl -sL https://github.com/ffuf/ffuf/releases/download/v2.1.0/ffuf_2.1.0_linux_amd64.tar.gz \
  | tar xz ffuf && chmod +x ffuf
```

> `jwt_tool` was also cloned but is broken on this box's Python 3.14, so the `alg:none` JWT in [A08](A08-data-integrity-failures.md) is forged with `base64` instead.

## 4. Verifying a solve from the CLI
Any challenge's status can be confirmed against the app's own API (no browser needed):
```bash
curl -s http://localhost:3000/api/Challenges/ \
  | python3 -c 'import sys,json;d=json.load(sys.stdin)["data"];print("SOLVED:",len([c for c in d if c["solved"]]),"/",len(d));[print(" -",c["name"]) for c in d if c["solved"]]'
```

## 5. (Optional) Intercepting proxy
For the browser-driven version of any of these, point the browser through **Burp Suite** (`127.0.0.1:8080`) and repeat the request from **Repeater** — the same request/response shown in each writeup's `curl` is what you'd see/edit in Burp.
