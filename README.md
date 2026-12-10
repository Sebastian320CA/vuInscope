# VulnScope

**A vulnerability registry and static analyzer.**
Upload a compressed project and VulnScope shows you **where the bugs are, how likely an attack is, whether the project passes a Quality Gate, and how to fix each finding**. Results can be downloaded as a PDF report.

**Live demo:** <https://vulnscope-sigma.vercel.app>

Evolution of the Group 4 project for *Cloud Computing for Software Development*.

---

## Table of contents

- [Features](#features)
- [Supported languages and files](#supported-languages-and-files)
- [Quality Gate](#quality-gate)
- [PDF report](#pdf-report)
- [Quick start](#quick-start)
- [API](#api)
- [Hexagonal architecture](#hexagonal-architecture)
- [Language and color modes](#language-and-color-modes)
- [Deployment](#deployment)
- [Security](#security)
- [Limitations](#limitations)
- [Changes from the original project](#changes-from-the-original-project)
- [Authors](#authors)

---

## Features

| Feature | Where it lives |
|---|---|
| Landing page that explains the project, with a "Launch console" button | `/` → `/app` |
| Upload a compressed project (`.zip`, `.tar`, `.tar.gz`, `.tar.bz2`, `.tar.xz`) **or a single source file** (`main.c`, `App.java`, `app.py`…) | `adapters/outbound/archive_reader.py` |
| Vulnerability detection with file and line: 58 built-in rules (55 code patterns and 3 file-name checks), including 13 for **C/C++** and 9 for **Java** | `domain/rules.py`, `domain/scanner.py` |
| **Quality Gate**: Pass / Pass with warnings / Fail verdict based on finding severity | `domain/gate.py` |
| **PDF report** with header, summary, findings table and per-severity cards | "Download report (PDF)" button · `static/css/site.css` (section 12) |
| JSON report | "Download report (JSON)" button |
| **Optional AI code review**: a model reads the files and reports vulnerabilities on its own (any language), and its output is validated | `application/ai_review.py` |
| How to fix it: a fix and an example for each finding, plus an AI assistant | `application/use_cases.py` (`AIAdvisor`) |
| Key-less public AI API (Pollinations.AI by default, configurable) | `adapters/outbound/ai_http.py` |
| Markov chain: attack-path risk (0–100 score and most likely path) | `domain/markov.py`, `domain/risk.py` |
| Mitigation playbooks (simulation) | `domain/playbooks.py` |
| Exact duplicates are blocked on create (HTTP 409 plus a notice) | `RegistryService`, `UNIQUE` index in SQLite |
| English UI by default, with an **EN / ES** switch | `static/js/i18n.js`, `/api/rule-text?lang=es` |
| 6 color modes (Auto, Light, Dark, High contrast, Ocean, Sand) | Top bar · `static/css/site.css` |
| Strict CSP with no inline scripts | `adapters/inbound/http/app.py` |

---

## Supported languages and files

| Coverage level | What it detects | Languages / files |
|---|---|---|
| **Language-specific rules** | SQL and command injection, unsafe deserialization, XXE, dangerous function calls, etc. | Python · JavaScript / TypeScript · PHP · **Java** (also Kotlin and Scala) · C / C++ |
| **General rules** | Hard-coded secrets, weak hashes and ciphers, disabled TLS, open CORS, `http://` URLs | All of the above, plus Go, Ruby, Rust and C# |
| **Infrastructure and config** | Risky cloud and container settings, secrets in config files | Terraform, Dockerfile, YAML, JSON, shell scripts, `.env`, `.properties`, `.toml` |
| **Templates** | XSS sinks | HTML and Jinja templates |
| **File names** | Private keys, `.env` files and databases committed to the project | Any file |
| **AI review (optional)** | Vulnerabilities in code the rules do not cover | Any language |

Dependency folders (`node_modules`, `.venv`, `.git`, etc.) are skipped.

---

## Quality Gate

After each scan, the console shows a banner with the project verdict, based on the number of findings per severity:

| Verdict | Condition |
|---|---|
| **Fail** | Any **critical** finding, or **more than 2** high findings |
| **Pass with warnings** | Any **high** finding, or **more than 5** medium findings |
| **Pass** | None of the above |

The banner states which condition was exceeded (for example, "4 high (limit 2)").

**To change the limits:** edit `FAIL_LIMITS` and `WARN_LIMITS` in `src/vulnscope/domain/gate.py`. The banner text is in `templates/app.html` and its Spanish translation is in `static/js/i18n.js`.

> The Quality Gate only counts findings by severity. A "Pass" does not mean the project is safe: the analysis is static and can miss issues.

---

## PDF report

The **Download report (PDF)** button opens the browser print dialog with a layout designed for paper. To save it, choose **Destination: Save as PDF**.

The report includes:

1. **Header:** logo, title, name of the analyzed file and date.
2. **Page 1:** Quality Gate verdict, risk score, counts per severity and attack path.
3. **Page 2:** findings summary table (severity, finding and location).
4. **Following pages:** each finding with its code, the highlighted line and how to fix it.
5. **Footer:** page number (in recent browsers).

The PDF is always printed in light colors on white paper, whatever color mode is selected. The layout is in section `12. PRINT / PDF` of `static/css/site.css` (`@media print` block) and the button action is in `static/js/app.js`.

---

## Quick start

```bash
# 1. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate          # fish: source .venv/bin/activate.fish
                                   # Windows: .venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt -r requirements-dev.txt

# 3. Start the app
python wsgi.py
```

Open <http://127.0.0.1:5000>. In development mode the credentials are `admin` / `demo123`.

Optional commands:

```bash
python scripts/seed.py     # load sample data
python -m pytest           # run the tests
```

---

## API

Routes marked **Token** need a bearer token from `POST /login`. The rest are public and rate limited.

| Method and path | Access | Purpose |
|---|---|---|
| `POST /login` | Public | Exchange `username` and `clave` for a JWT |
| `GET /healthz` | Public | Health check |
| `GET /api/vulnerabilidades` | Public | List registered vulnerabilities |
| `GET /api/vulnerabilidades/<id>` | Public | Read one |
| `POST /api/vulnerabilidades` | **Token** | Create one (409 for an exact duplicate) |
| `POST /api/vulnerabilidades/bulk` | **Token** | Create several from a list of findings |
| `PUT`, `DELETE /api/vulnerabilidades/<id>` | **Token** | Update or delete one |
| `GET /api/vulnerabilidades/<id>/playbook` | **Token** | Mitigation playbook for a registered vulnerability |
| `POST /api/scan` | Public | Scan an uploaded archive or source file |
| `GET /api/rules` | Public | List the built-in rules |
| `GET /api/rule-text?lang=es` | Public | Rule names and fixes in Spanish |
| `POST /api/playbook` | Public | Playbook for a rule |
| `POST /api/ai/explain`, `POST /api/ai/summary` | Public | AI explanation of a finding / summary of a scan |

Field names such as `titulo` and `cve_codigo` are kept from the original project for compatibility.

---

## Hexagonal architecture

```
domain/         Pure rules (models, scanner, Quality Gate, Markov, playbooks,
                redaction). No Flask, no SQL
application/    Ports (ports.py), use cases (use_cases.py) and the AI review
                (ai_review.py)
adapters/
  inbound/http  Flask: routes, security headers, rate limiting
  outbound/     SQLite, safe archive reader, AI client, JWT and password hashing
bootstrap.py    The only place where adapters are wired to ports
```

Replacing SQLite with Postgres, or Pollinations with another AI provider, only requires **writing a new adapter**. The domain does not change.

---

## Language and color modes

The **EN | ES** switch and the color menu are in the top bar of the landing page and the console. The choice is saved in the browser (`localStorage`).

The language changes the interface text, rule names and fixes, playbooks, the Quality Gate, the PDF header and the AI reply (the model is asked to answer in Spanish).

**To add a language:**

1. Add the keys to `ES` in `static/js/i18n.js`.
2. Add the rule text to `domain/i18n_es.py`.

**When you add a rule** in `domain/rules.py`, also add its translation to `RULE_TEXT_ES` (`domain/i18n_es.py`). Without it, the `/api/rule-text?lang=es` endpoint fails.

> The landing page computes the rule total automatically. Its Spanish translation in `i18n.js` contains that number as plain text, so if the total changes you must update it there too.

---

## Deployment

### Docker (recommended for production)

1. Copy the configuration and fill it in:

   ```bash
   cp .env.example .env
   python scripts/hash_password.py   # generates ADMIN_PASSWORD_HASH
   ```

   | Variable | Description |
   |---|---|
   | `APP_ENV` | Use `production` to enable strict validation |
   | `SECRET_KEY` | Key used to sign JWTs (32+ characters) |
   | `ADMIN_PASSWORD_HASH` | Hash of the administrator password |
   | `ALLOWED_HOSTS` | Comma-separated list of allowed host names |
   | `TRUSTED_PROXIES` | Use `1` if there is a reverse proxy in front |
   | `DATABASE_PATH` | SQLite file path (`/data/vulnscope.db` in the container) |
   | `AI_ENABLED` | Set to `0` to disable all external AI calls |
   | `AI_URL` / `AI_MODEL` | Endpoint and model of the AI provider |

   > With `APP_ENV=production` the app **refuses to start** if `SECRET_KEY`, `ADMIN_PASSWORD_HASH` or `ALLOWED_HOSTS` is missing.
   > Never commit the `.env` file: create it directly on the server.

2. Start the container (non-root user, read-only filesystem, no capabilities):

   ```bash
   docker compose up -d --build
   ```

3. Put a reverse proxy with TLS in front (Caddy, Nginx or an ALB).

### Vercel

The repository exposes the Flask app as `app` in `wsgi.py`, so Vercel can deploy it without extra configuration. Things to know:

- Vercel's filesystem is read-only except `/tmp`. When `VERCEL` is set and `DATABASE_PATH` is not, the SQLite database is created at `/tmp/vulnscope.db`. **Data is ephemeral**: it is lost on cold starts and is not shared between instances. This is fine for a demo, not for storing real data.
- Environment variables are not copied when you fork a repository or create a new Vercel project. Set them in **Settings → Environment Variables**.
- Without `APP_ENV=production` the app starts in development mode: the admin password is `demo123` and the signing key is random per instance, so a login token may not be valid on another instance. For a stable public deployment set `APP_ENV`, `SECRET_KEY`, `ADMIN_PASSWORD_HASH` and `ALLOWED_HOSTS` (your Vercel domain).

### Static file caching

`SEND_FILE_MAX_AGE_DEFAULT` in `adapters/inbound/http/app.py` controls how long the browser caches `app.js`, `site.css` and `i18n.js` (3600 s in production). While developing, set it to `0` or use *Disable cache* in the browser dev tools to see changes right away.

---

## Security

**Headers and browser**
- Strict CSP with no inline code (`script-src 'self'`), HSTS, X-Frame-Options, nosniff, Referrer-Policy, Permissions-Policy, COOP/CORP.
- AI output and scan data are rendered only with `textContent`.

**Authentication and access**
- JWT (HS256) with `exp`, `iss` and `iat`; passwords stored only as salted hashes.
- Per-endpoint rate limiting and account lockout after 5 failed logins (5 minutes).
- `Host` header validation.

**Uploaded files**
- Limits on size, number of entries and decompression ratio (protection against zip-slip, symlinks and zip/tar bombs).
- Format detection by magic bytes.
- Uploaded content is read in memory and never executed or written to disk.

**Data and AI**
- Secrets are masked before being displayed or sent to the AI.
- Prompt injection mitigation (the code is marked as untrusted data).
- Parameterized SQL.
- Generic error messages to the client (details only in logs).

---

## Limitations

- **Public AI service:** the default provider (`text.pollinations.ai`) is a third-party service whose availability and model names can change. Adjust `AI_URL` / `AI_MODEL` if needed. If the service fails, the app falls back to built-in guidance and keeps working.
- **Privacy:** code sent to a public service leaves your control. The AI review sends the source code (with secrets already masked) and only runs if you tick *Analyze the code with AI*. For private code, leave it unticked or set `AI_ENABLED=0`.
- **AI review:** it reviews at most 10 chunks (about 12,000 characters each) per scan, prioritizes files that already have findings, and has a 50-second budget. If the service does not answer, the interface says so instead of showing zeros. AI findings are validated (real line, allowed severity and CWE) but can still be false positives.
- **Quality Gate:** the limits are fixed in code (`domain/gate.py`) and cannot be changed from the interface. A "Pass" does not prove the code is safe.
- **PDF report:** it is generated through the browser's print function, so its look depends on the browser. Recent Chrome and Edge give the best result (the page number in the footer needs Chrome 131 or later). It includes at most the first 300 findings and respects the active severity filter.
- **Language coverage:** language-specific rules cover Python, JavaScript/TypeScript, PHP, Java and C/C++. Other languages only get the general rules, so use the AI review for them.
- **Scaling:** the rate limiter and account lockout live in memory (one worker). With several workers or instances, use Redis or the proxy's limiter.
- **Users:** there is a single administrator defined in configuration. SQLite is enough for a small group.
- **Static analysis:** it is pattern based, can produce false positives and false negatives, and does not replace an audit.

---

## Changes from the original project

**New in the current version**
- **Quality Gate** with a Pass / Pass with warnings / Fail verdict (`domain/gate.py`).
- **9 Java rules** (`JAV001`–`JAV009`): concatenated SQL, system commands, deserialization, predictable random numbers, disabled TLS, XXE, `printStackTrace`, overly broad `catch` and a password in the JDBC URL.
- **PDF report** with its own print layout.
- **Vercel support:** the database defaults to `/tmp` when running on Vercel.
- The **lifecycle forecast** (a Markov chain over the state history) was removed. The Markov chain is kept for attack-path risk.

**Fixed (previous version)**
- Scanning a `.c` project or file returned all zeros: the scanner had no C/C++ rules, and the AI only "explained" existing findings (with 0 findings it was not even called). There are now C/C++ rules and a real AI code review. The scanner also accepts `.cc`, `.cxx`, `.hpp`, `.hh`, `.hxx` and single files.
- Comments in C no longer hide real code (`*p = x;`, `--i;`, `#define …`).
- Gunicorn timeout raised to 120 s because of the AI review.

**Fixed (initial version)**
- Plain-text `SECRET_KEY` and password.
- `debug=True`.
- Login 401 response using a `token` key.
- `puntaje_cvss = NaN` being accepted.
- Markov chain returning huge values when "closed" was unreachable.
- `.db` and `.venv` files inside the repository.

**API compatibility**
- Routes and fields are kept (`/login`, `/api/vulnerabilidades`, `titulo`, `cve_codigo`…).
- The identifier also accepts `CWE-NNN`.
- The playbook now returns `{strategy, steps[]}` in English.
- The `/api/scan` response now includes a `gate` field.

**Duplicates**
- An "exact" duplicate has the same title, identifier, severity, status and score (after trimming whitespace).
- Editing a record so that it matches another one is also blocked.

---

## Authors

Group 4, Cloud Computing for Software Development: Daimerson Avila, Juan Bonilla, Sofia Siza, Sebastian Cetina.
