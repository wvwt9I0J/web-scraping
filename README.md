# SiteScope — Modular Web Scraping & Defensive Security Posture Platform

![Go](https://img.shields.io/badge/Go-1.25-00ADD8?logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![UI](https://img.shields.io/badge/UI-Tkinter-4B8BBE)
![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen)

**SiteScope** (`web-scraping`) is a lightweight, modular desktop and CLI platform that combines **polite web scraping** with **passive defensive security posture auditing**, **bounded TCP port visibility on authorized targets**, **masked local source-code secret scanning**, and **hardware-aware resource protection (`ResourceGuard`)**.

Built as an open-source foundation, it pairs a **zero-dependency Go core engine** with a **Python/Tkinter desktop dashboard** and a simple **Python plugin system** — designed to be fast, easy to run, low on system resources, and straightforward for the community to extend.

> [!IMPORTANT]
> **Ethical & Authorized Use Notice:** This tool is designed strictly for defensive visibility, content extraction respecting site policies, and security posture checks on systems you own, local test environments, or targets for which you have explicit written authorization.

---

## Why This Project Exists

Most web scraping and security reconnaissance tools are either heavy, difficult to configure, tied to cloud services, or completely separated from each other. SiteScope brings core web extraction and essential defensive checks together in one lightweight, transparent, local-first tool.

Its guiding engineering principle is **high execution speed with minimal hardware strain**: the core engine compiles to a single zero-dependency Go binary, while live CPU and RAM telemetry automatically throttles workload intensity so scans never overload or overheat your host machine.

---

## What This Project Does (Core Features)

1. **Polite Web Scraping (`scraper`)**
   - Respects `robots.txt`, configurable request delays, body size limits, and concurrency caps.
   - Extracts page titles, meta tags, links, and summaries.
   - Supports optional HTTP proxy routing.
2. **Passive Security Posture Auditing (`audit`)**
   - **DNS:** Checks SPF and DMARC record presence and configuration.
   - **SSL/TLS:** Inspects certificate validity, expiration dates, and chain details.
   - **HTTP Security Headers:** Evaluates headers such as HSTS, CSP, `X-Frame-Options`, and `X-Content-Type-Options`.
   - **`security.txt`:** Verifies `/.well-known/security.txt` availability.
3. **Authorized Port Visibility (`portcheck`)**
   - Uses standard TCP connect (`-sT`) Nmap checks on a single authorized hostname or IP (capped at 50 ports, with no evasion or exploitation flags).
   - Provides service/risk classifications alongside defensive recommendations.
4. **Masked Local Secret Scanning (`secretscan`)**
   - Scans a local source directory for accidentally committed API key or credential patterns.
   - Reports findings with **masked values** so sensitive secrets are never exposed in logs or reports.
5. **Hardware-Aware Resource Protection (`sysmon` & `ResourceGuard`)**
   - Monitors host CPU and RAM via native Windows APIs (`GetSystemTimes`, `GlobalMemoryStatusEx`) with cross-platform fallback files.
   - Automatically throttles or pauses execution whenever configured CPU/RAM thresholds are exceeded.
6. **Dual-Format Reporting & Plugins (`reporter` & `plugins/`)**
   - Streams live NDJSON events to the dashboard while saving structured JSON and human-readable TXT reports locally (excluded from Git via `.gitignore`).
   - Runs extensible Python post-processing plugins (includes `example_csv_export.py`).

---

## Architecture & Tech Stack

```text
.
├── baslat.bat                     # Builds the Go engine if missing and launches the desktop UI (Windows)
├── config.json                    # Rate limits, hardware thresholds, output paths, and module settings
├── .env.example                   # Environment variable & API/proxy template (.env is excluded from Git)
├── .gitignore                     # Excludes secrets, local scan reports, binaries, and caches
├── engine/                        # Zero-dependency Go core engine
│   ├── go.mod                     # Go 1.25 module definition
│   ├── cmd/sitescope/main.go      # CLI entrypoint and modular execution pipeline
│   └── internal/
│       ├── scraper/               # robots.txt-compliant web scraper & HTML parser
│       ├── audit/                 # Passive DNS (SPF/DMARC), SSL/TLS, HTTP headers & security.txt auditor
│       ├── portcheck/             # Bounded Nmap TCP (-sT) port visibility for a single authorized host
│       ├── secretscan/            # Local source-code secret scanner with masked findings
│       ├── sysmon/                # Native Windows API CPU/RAM monitor & ResourceGuard (with fallback)
│       ├── reporter/              # Concurrent JSON and human-readable text report writer
│       ├── config/                # Configuration loader and safe default bounds
│       ├── events/                # Live NDJSON event stream emitter
│       ├── model/                 # Shared report data models and Module interface
│       └── engine_test.go         # Core module unit tests
├── ui/
│   └── app.py                     # Python/Tkinter desktop dashboard
└── plugins/
    └── example_csv_export.py      # Example post-processing Python plugin (CSV export)
```

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Core Engine** | **Go 1.25** | Zero-dependency, compiled, high-speed, low-memory scraping & auditing pipeline |
| **Desktop UI & Plugins** | **Python 3.9+ / Tkinter** | Lightweight desktop control panel, live log stream, telemetry bar, and plugin runner |
| **Port Visibility** | **Nmap (`-sT`)** | Optional standard TCP port state & service detection for authorized targets |
| **System Telemetry** | **Native Windows API** | Low-overhead CPU/RAM monitoring (`sysmon_windows.go`, plus `sysmon_other.go`) |
| **Data & Reporting** | **JSON / NDJSON / TXT / CSV** | Live event streaming, structured audit reports, and plugin exports |

---

## Quick Start

### Prerequisites

- **Go** `1.21+` (`1.25+` recommended to build the engine from source)
- **Python** `3.9+` (with `tkinter` included)
- **Nmap** *(optional — only needed when enabling `portcheck`)*

### 1. Clone & Configure Environment

Never hardcode API keys, proxy credentials, or personal settings in source files:

```powershell
git clone https://github.com/wvwt9I0J/web-scraping.git
cd web-scraping
Copy-Item .env.example .env
```

`.env`, compiled binaries (`bin/`), and local scan outputs (`belgeler/`) are ignored via `.gitignore` so personal configs and scan results are never committed.

### 2. Launch the Desktop Panel (Recommended on Windows)

Run `baslat.bat` to automatically compile `bin\sitescope-engine.exe` (if missing) and open the Tkinter dashboard:

```bat
baslat.bat
```

Or launch the UI directly with Python:

```powershell
python ui\app.py
```

### 3. Command-Line Usage (CLI)

```powershell
# Basic polite web scraping and passive security audit
.\bin\sitescope-engine.exe -url "https://example.com" -max-pages 5

# Include standard TCP (-sT) port visibility on an authorized target
.\bin\sitescope-engine.exe -url "http://127.0.0.1:8080" -portcheck=true -ports "80,443,8080"

# Run masked secret scanning on a local project directory only
.\bin\sitescope-engine.exe -scrape=false -audit=false -secretscan=true -local "C:\Path\To\Project"
```

### 4. Manual Build & Tests

```powershell
cd engine
go test ./...
go build -o ..\bin\sitescope-engine.exe .\cmd\sitescope
```

---

## Extensibility

### Adding a Go Module

1. Implement the `Module` interface (`Name()`, `Description()`, `Run(...)`) defined in `engine/internal/model/report.go`.
2. Register your module in `engine/cmd/sitescope/main.go` and rebuild the binary.

### Adding a Python Plugin

Drop a `.py` file into `plugins/` implementing `process_report(report: dict, json_path: str) -> str`. The desktop UI's **Plugins** tab discovers it automatically:

```python
def process_report(report: dict, json_path: str) -> str:
    # report: full JSON report dictionary produced by the Go engine
    # json_path: path to the saved .json report file
    return "Summary text displayed in the dashboard"
```

---

## Where the Community Can Take This Project (Vision & Roadmap)

SiteScope is an **early-stage open-source foundation**, and its modular design means there is enormous room to grow together. Here is where we envision the community taking it:

- **Cross-Platform System Telemetry (`sysmon`):** Extend native CPU, memory, and thermal monitoring to **Linux and macOS** so `ResourceGuard` works seamlessly everywhere.
- **Headless & JS-Rendered Scraping Modules:** Add optional browser-backed extraction adapters for modern SPA/dynamic websites alongside the ultra-fast static Go scraper.
- **Structured Data Extraction Pipelines:** Support declarative CSS selector, XPath, regex, and JSON-LD extraction rules defined via config or the UI.
- **Flexible Network, Proxy & VPN Layer:** Build clean integrations for SOCKS5 routing, proxy rotation, and open-source tunnel/VPN configurations directly from the dashboard.
- **Richer Plugin & Export Ecosystem:** Create community plugins for **HTML, Markdown, PDF, SQLite, and Parquet** exports, webhook/Slack notifications, and **historical scan diffing**.
- **Deeper Defensive Security Auditing:** Expand passive and authorized misconfiguration checks, WAF/rate-limit visibility, and standards-compliant vulnerability reporting.
- **Lightweight Local AI / Mini-Agent Triage:** Integrate compact local LLMs or mini-agents to automatically summarize, classify, and prioritize extracted data and security findings.
- **Multilingual UI & Accessibility:** Full English/Turkish (and more) localization, modern UI themes, and packaged installers.

Have an even bigger idea? Open an Issue or Discussion — this roadmap belongs to the community!

---

## We Need Your Support — Call for Community & Contributions

This project is just getting started, and **I would genuinely love the community's help to make it stronger, safer, faster, and more useful for everyone.**

Whether you are a seasoned engineer or making your first open-source contribution, there is a meaningful way for you to help:

- **Developers & Scraping Engineers:** Improve the Go engine, HTML parsing, structured extraction, concurrency, and cross-platform support.
- **Cybersecurity Researchers & Auditors:** Help review the codebase, refine defensive audit checks, strengthen safe scanning defaults, and validate accuracy against real standards.
- **Python & UI/UX Contributors:** Enhance the desktop dashboard, add localization, improve visualization of results, or build new post-processing plugins.
- **Testers & Writers:** Report bugs, write unit tests, improve documentation, and share real-world use cases.
- **Everyone:** **Star the repository**, share it with someone who might find it useful, and open Issues with your feedback and feature ideas!

### How to Contribute

1. **Fork** this repository to your GitHub account.
2. **Create a feature branch:**
   ```bash
   git checkout -b feat/your-awesome-idea
   ```
3. **Make your changes** and make sure Go tests pass:
   ```bash
   cd engine && go test ./...
   ```
4. **Commit your work** with a clear message:
   ```bash
   git commit -m "feat: describe your change"
   ```
5. **Push to your fork** and **open a Pull Request** against `main`.

> Every PR, issue, code review, suggestion, and star helps keep this project moving forward. Thank you for being part of it!

---

## License

No license file has been added yet — community feedback on the preferred open-source license (e.g., MIT or Apache-2.0) is welcome via Issues.
