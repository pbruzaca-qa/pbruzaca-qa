English | [Português (Brasil)](./README.pt-BR.md)

# Perseu's Bruzaca — QA Engineer

**API, Exploratory, Automation & Shift-Left Testing** · Brasil

Focused on **test strategy, acceptance criteria verification, exploratory investigation, defect triage, and automated validation** across web, API, and CLI systems — checking business rules, concurrency integrity, accessibility, and failure recovery rather than stopping at `HTTP 200`.

I use AI-assisted development (`vibe coding`) to build the **Systems Under Test (SUTs)** and implement test suites, while owning test strategy, acceptance criteria definition, result verification, defect investigation, and quality gate decisions.

---

## Core QA Practice

| Area | What I Practice & Verify |
| :--- | :--- |
| **Strategy & Investigation** | Shift-Left requirements review, exploratory testing, deterministic test oracles, and root-cause triage (separating real bugs from controlled fault injection) |
| **API & Business Logic** | Contract and negative-path validation, idempotency replays, RBAC & Separation of Duties (SoD), and transaction concurrency |
| **E2E, Accessibility & Load** | Cross-viewport browser automation (`Playwright`), WCAG 2.1 AA audits (`Axe`), `k6` load/contention tests, and `Lighthouse` checks |
| **CI/CD & Observability** | Independent `GitHub Actions` quality gates with Markdown summaries, telemetry (`Google Sheets` / `Looker Studio`), and uptime monitoring |

---

## QA Portfolio & Verifiable Evidence

### 1. [Hesperis Grid](https://github.com/pbruzaca-qa/hesperis-grid) · [`Live App`](https://hesperis-grid.vercel.app) (`v1.0.4`)
Simulated enterprise energy, trading, finance, supply chain, and governance platform (`Next.js 16`, `Neon PostgreSQL 16` — 53 tables) built as a full-stack QA Lab.
- **What I Tested:** RBAC/SoD rules, financial/thermal precision, Chaos Monkey toggles (with anti-lockout), and database row-locking under concurrent schedules (`SELECT ... FOR UPDATE`).
- **Measured Scope:** **27** unit tests, **18** DB/HTTP integration tests, **5** Playwright E2E specs, and **3** k6 suites (`smoke`, `load`, `contention`). Production Lighthouse scored **100/100/100/100** (Performance / Accessibility / Best Practices / SEO) on Desktop (Mobile: **77** Performance / **100** Accessibility, Best Practices & SEO).
- **Proof:** [`Tests`](https://github.com/pbruzaca-qa/hesperis-grid/tree/main/tests) · [`QA & Security Docs`](https://github.com/pbruzaca-qa/hesperis-grid/blob/main/docs/QA_AND_SECURITY.md) · [`CI Runs`](https://github.com/pbruzaca-qa/hesperis-grid/actions) · [`Baseline`](https://github.com/pbruzaca-qa/hesperis-grid#readme)

### 2. [Graias Fintech](https://github.com/pbruzaca-qa/graias-fintech) · [`Live App`](https://graias-fintech.vercel.app) (`v1.1.2`)
Simulated digital bank (`Next.js 14`, `Upstash Redis`) designed for manual, exploratory, API, E2E, and load testing.
- **What I Tested:** Transfer limits, card credential boundaries, Chaos failure recovery (`500`/`504`/`429`), anonymous HMAC-SHA256 session isolation, and **3** documented exploratory bug regressions.
- **Measured Scope:** **46** Postman/Newman requests (**67** assertions across **13** REST routes), **23** Playwright E2E tests (**8** specs, including same-session concurrency), and k6 smoke/load suites. Live Vercel Lighthouse (`13.5.0`) scored **100** Accessibility and **100** Best Practices on Desktop & Mobile (Performance: **88** Desktop / **69** Mobile).
- **Proof:** [`Tests`](https://github.com/pbruzaca-qa/graias-fintech/tree/main/tests) · [`QA Playbook`](https://github.com/pbruzaca-qa/graias-fintech/blob/main/QA_PLAYBOOK.md) · [`Test Catalog`](https://github.com/pbruzaca-qa/graias-fintech/blob/main/docs/TEST_CATALOG.md) · [`Bug Log`](https://github.com/pbruzaca-qa/graias-fintech/blob/main/docs/bugs/bugs-log.md) · [`CI Runs`](https://github.com/pbruzaca-qa/graias-fintech/actions)

### 3. [Graias Lab](https://github.com/pbruzaca-qa/graias-lab) · [`Looker Dashboard`](https://datastudio.google.com/s/tE15i_iLrFY) (`v1.3.1`)
Multi-agent CLI QA simulator (`Node.js`, `Google Gemini SDK`, `Google Sheets API`) where deterministic JavaScript Test Oracles audit AI-generated requirements, test data, and mock backend responses.
- **What I Tested:** Sequential PO → SM → Dev contracts across **11** payment scenarios (`PAY-001`–`PAY-011`) and Shift-Left exploratory runs (**15%** fault injection).
- **Measured Scope:** **100** audited multi-agent runs in campaign `GRAIAS-LAB-S01` (executed on `v1.1.0`: **59 PASS / 41 MISMATCH**, uncovering critical race condition `BUG-PAY-001`), backed by Google Sheets / Looker Studio telemetry, Markdown evidence reports, and **9** offline `node:test` unit tests verifying oracle, CLI, and reporting contracts on `v1.3.1`.
- **Proof:** [`Oracle Unit Tests`](https://github.com/pbruzaca-qa/graias-lab/blob/main/tests/oracle.test.js) · [`Campaign Report`](https://github.com/pbruzaca-qa/graias-lab/blob/main/docs/CAMPAIGN_REPORT.md) · [`Test Cases`](https://github.com/pbruzaca-qa/graias-lab/blob/main/docs/test-cases/test-cases-catalog.md) · [`Bug Log`](https://github.com/pbruzaca-qa/graias-lab/blob/main/docs/bugs/bugs-log.md) · [`CI Runs`](https://github.com/pbruzaca-qa/graias-lab/actions)

### 4. [Hermes Hesgrid](https://github.com/pbruzaca-qa/hermes-hesgrid) · [`Live Showcase`](https://hermes-hesgrid.vercel.app) · [`Collaborator Repo`](https://github.com/hermes-hesgrid/hermes-hesgrid) (`v1.0.0`)
Static institutional showcase (`HTML5`, `CSS3`, `Vanilla JS`) paired with an external read-only GitHub Actions AI collaborator (`@hermes-hesgrid`) for `Engineering Review`, `QA Analysis`, and `Oracle Audit`.
- **What I Tested:** HTML/CSS/JS contracts, accordion keyboard/DOM states, WCAG 2.1 AA contrast and accessibility, and live Vercel HTTP security headers (`CSP`, `HSTS`, `XFO`, `nosniff`).
- **Measured Scope:** **17** `node:test` unit/contract tests, **20** Playwright + `@axe-core/playwright` checks (**0** WCAG 2.1 AA violations across Desktop `1280×800` & Mobile `390×844` Chromium), **26/26** live edge-header k6 checks, and Desktop Lighthouse **100/100/100/100** (Mobile: **81** Performance / **100** Accessibility, Best Practices & SEO).
- **Proof:** [`Tests`](https://github.com/pbruzaca-qa/hermes-hesgrid/tree/main/tests) · [`Axe A11y Spec`](https://github.com/pbruzaca-qa/hermes-hesgrid/blob/main/tests/e2e/error-and-a11y.spec.mjs) · [`CI Runs`](https://github.com/pbruzaca-qa/hermes-hesgrid/actions) · [`Integrity Prompt`](https://github.com/hermes-hesgrid/hermes-hesgrid/blob/main/.github/hermes/system_prompt.md)

---

## Trivia

- **Background:** Degree in Management Processes (*Tecnólogo em Processos Gerenciais*), backed by practical experience in loss prevention, retail and hospitality operations, customer service, and visual/editorial craft — habits that naturally carry over into risk awareness, process discipline, visual clarity, and spotting defects.
- **Career Transition:** Entered software QA without a formal IT degree through independent study and daily hands-on practice — starting with handwritten notebooks used to map architectures and workflows before moving from **Termux** on an Android phone (`graias-lab`) to a **4 GB RAM** Windows laptop.
- **Working Under Constraints:** Hardware limits shaped concrete architectural choices across the portfolio: offloading PostgreSQL to **Neon** cloud databases, avoiding heavy local container dependencies, self-hosting fonts for deterministic CI builds, and keeping production bundles lean.
- **Connected Ecosystem Lore:** Each project's architecture documentation closes with a `Trivia & Ecosystem Lore` section linking a shared mythological thread — from the Graeae's sequential turns (**Act I: `graias-lab`**) and shared eye (**Act II: `graias-fintech`**), through an independent enterprise grid (**Act III: `hesperis-grid`**), to an external observer questioning every oracle (**`hermes-hesgrid`**).

---

## Connect

- **GitHub:** [@pbruzaca-qa](https://github.com/pbruzaca-qa)
- **Flagship Live SUT:** [hesperis-grid.vercel.app](https://hesperis-grid.vercel.app)
- **Email:** [pbruzaca.qa@gmail.com](mailto:pbruzaca.qa@gmail.com)
