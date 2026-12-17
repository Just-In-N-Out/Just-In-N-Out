<h1 align="center">Justin Issa</h1>
<h3 align="center">Software Engineer | Data Pipelines, Full-Stack & Security</h3>

<p align="center">
  <a href="https://justinissa.dev">justinissa.dev</a> ·
  <a href="https://linkedin.com/in/justin-issa-73417425a">LinkedIn</a> ·
  <a href="mailto:issajustin04@gmail.com">issajustin04@gmail.com</a>
</p>

---

## About Me

I'm a software engineer who builds data pipelines, scrapers and full-stack apps, and designs them with security in mind from day one.

B.S. in Software Engineering from Arizona State University (GPA 3.89, May 2026). Now pursuing an M.S. in Cybersecurity at Georgia Tech, Information Security track (Fall 2026 – May 2028). My focus:

- **Data pipelines and scraping**: rate-limited integrations, scheduled jobs, normalized PostgreSQL catalogs
- **Full-stack engineering**: TypeScript, React, Supabase/PostgreSQL, Python APIs
- **Security**: Row-Level Security, CI security gates, AI/LLM hardening
- **AI-assisted delivery**: multi-agent workflows on Claude Code, with tests and human review on every merge

---

## Experience

### Software Engineer Intern @ Leorna
`PostgreSQL` `ClickHouse` `Go` `Claude Code`
> Aug 2026 – Dec 2026 · Remote

- Delivered 33 stories through 39 merged PRs in an existing codebase, each reviewed by a teammate, by directing my Agentic Delivery Pipeline on Claude Code
- Built a usage-data pipeline: an ingest endpoint that validates before any write, a ClickHouse table, and an admin report (38 tests)
- Authored 11 of 35 PostgreSQL migrations with tested rollbacks, and built 16 internal admin pages

### Web Developer Infrastructure Intern @ GRO
`Headless Chrome` `Web Scraping` `Parallel Processing`
> Aug 2026 – Dec 2026 · Remote

- Built an importer that scrapes existing WordPress sites in headless Chrome and rebuilds them as editable pages; used to build 5 websites in 2 weeks
- Cut scrape time per page from 33–35 to 3.4–3.7 minutes (about 9x) by running 4 Chrome instances in parallel, and stopped duplicate uploads with SHA-256 marks checked 50 at a time
- Tested changes before release with 4,218 unit tests at 0 failing and 628 real-browser tests

### Information Security Intern @ Exquitech Group
> May 2026 – Jul 2026 · Dubai, UAE (Remote)

- Authored gap-assessment reports for Data Classification & DLP and Saudi PDPL, covering 105 controls
- Created an Integrated Control Framework of 49 controls across 5 domains, and a Target Operating Model with a RACI matrix across 3 workstreams

### Software Engineering Intern @ [LinkClicks](https://linkclicks.io) ([3dsearch.org](https://3dsearch.org/))
`Python` `Django` `Celery` `React` `PostgreSQL` `GitHub Actions`
> Aug 2025 – May 2026 · Remote

- Built data pipelines for a search platform that aggregates 3D-model listings from 5 platforms into a normalized 10-table PostgreSQL catalog, with a Python API and React front end
- Built the MyMiniFactory integration end to end (rate-limited client, metadata extraction, persistence, tests) and the original scheduled-job setup in Celery
- Engineered a thread-safe token-bucket rate limiter with backoff and Retry-After handling that keeps 5 scraper integrations from being banned; 8 pytest cases
- Automated cleanup of scraped listing text with an LLM batch job that keeps the original untouched and validates every output, and set up the repo's first CI with a migration-drift gate

---

## Featured Projects

### [MinimaLog](https://github.com/Just-In-N-Out/MinimaLog): Workout Tracking App
`TypeScript` `React` `Supabase` `PostgreSQL` · [minimalog.fit](https://minimalog.fit)

- React/TypeScript app on Supabase (Postgres, Auth, Storage, Edge Functions) with Row-Level Security across 20+ tables and GIN/trigram indexes for text search
- Offline-first sync engine that queues changes and reconciles with Postgres on reconnect, resolving temporary client IDs to server IDs; fixed a race that wrote stale IDs back into the cache

### [LLM Vulnerability Scanner](https://github.com/Just-In-N-Out/LLM-Vulnerability-Scanner): AI/LLM Security Scanner
`Python` `asyncio` `GitHub Actions` `SARIF` `OWASP LLM Top 10`

- Deterministic rule engine (18 rules across 4 OWASP LLM Top 10 categories) flagging credential leakage, prompt-injection hijacks and XSS/SQLi/shell payloads in model output; 103 passing tests
- Async attack client for Gemini, OpenAI and Ollama, packaged as a GitHub Actions workflow that reports SARIF to the GitHub Security tab behind a merge-blocking gate

### [DevSecOps Pipeline](https://github.com/Just-In-N-Out/devsecops-pipeline): Reusable CI Security Pipeline
`GitHub Actions` `Bash` `SARIF`

- Reusable GitHub Actions pipeline with 6 parallel scan stages (secrets, SAST, dependency CVEs, IaC, container, SBOM) across 5 scanners, all reported to the GitHub Security tab
- Severity gate with a baseline diff so older repos can onboard without being blocked by existing findings; 5 releases

---

## Tech Stack

<div align="center">

**Languages & Frameworks**

<img src="https://skillicons.dev/icons?i=ts,js,python,go,react,nodejs,django,postgres,supabase" />

**Tools & DevOps**

<img src="https://skillicons.dev/icons?i=git,github,githubactions,docker,linux,bash" />

</div>

---

## My Contributions

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Just-In-N-Out/Just-In-N-Out/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Just-In-N-Out/Just-In-N-Out/output/github-contribution-grid-snake.svg" />
    <img alt="github-snake" src="https://raw.githubusercontent.com/Just-In-N-Out/Just-In-N-Out/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>
