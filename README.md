<div align="center">
  <h1>Sellbird — Local Multi-Product AI Sales Agent</h1>
  <p><strong>EDXSO Assignment 2 fork of Sellbird (formerly Harvey) — fully local, no cloud AI, no paid APIs</strong></p>
  <p><em>Profiles businesses, scores prospects per product, drafts personalised email and classifies replies — all with a local Ollama model on your own machine.</em></p>

  [![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
  [![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
  [![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-black)](https://ollama.com/)
  [![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
</div>

<br />

| | |
|---|---|
| **Live website** | None — this is a local-only tool (dashboard on `http://127.0.0.1:5555` when you run it) |
| **Repository** | https://github.com/iamartya15/edxso-harvey-local-sales-agent |
| **Walkthrough video** | [Watch the 42-second walkthrough (MP4)](https://drive.google.com/file/d/1gos-vntMhyCvXAUHrigWhh3sO90B0W-L/view) |
| **Full demo recording in the repo** | `video/demo-harvey-local-sales-agent.mp4` (7 min 24 s) — [also on Drive](https://drive.google.com/file/d/1hdO8YvvLJVDa7XUZmj2AZjLlikgSlYeo/view) |
| **All README media** | [Screenshots, GIF, cards and videos (Google Drive folder)](https://drive.google.com/drive/folders/1qni7XLuvIcr40yaNee9bKhiyIXRJZjzC) |
| **Upstream project** | [Sellbird](https://github.com/ethanplusai/sellbird) v0.4.0 by ethanplusai (AGPL-3.0) |

This is a fork of Sellbird 0.4.0 rebuilt for **EDXSO Assignment 2** as a **fully local, multi-product AI sales agent**: a FastAPI + SQLite application that profiles businesses, builds a product-specific ICP, researches prospects, classifies buying signals, writes a problem statement, scores each prospect per product, drafts a personalised email and classifies replies — with all inference done by a local **Ollama** model (Qwen3) on your own machine.

It is **not** a cloud AI product. There is no OpenAI / Anthropic / Gemini key, no Claude or ChatGPT subscription, no paid verifier, and no data leaving the machine. When Ollama is unavailable, workflows fall back to explicitly labelled deterministic templates — never to a silent cloud model.

This README documents everything in the project, **including what works and what does not**, following the project's own evidence files. Verification in this README rests on the project's recorded evidence dated **17 November 2026** (offline-test reports, Ollama smoke test, full pytest log in `evidence/`) and on the dashboard screenshots shipped in `docs/screenshots/`. The app was not re-run for this README revision, so statuses below say "verified 17 Nov 2026 (project evidence)" where that is the basis.

**Status legend:** ✅ Working (verified in project evidence) · ⚠️ Partial / with conditions · ❌ Not working / not available / deliberately not built

---

## Table of contents

1. [Demo video and animated tour](#demo-video-and-animated-tour)
2. [Feature list A–Z](#feature-list-az)
3. [Screenshots and evidence cards](#screenshots-and-evidence-cards)
4. [What works (verified)](#what-works-verified-17-nov-2026-project-evidence)
5. [What does NOT work / partial](#what-does-not-work--partial-honest-list)
6. [The 8 workflows](#the-8-workflows)
7. [Sample data](#sample-data)
8. [Dashboard pages](#dashboard-pages)
9. [Tech stack](#tech-stack)
10. [Run it locally](#run-it-locally)
11. [Docs](#docs)
12. [Author](#author)
13. [License](#license)

---

## Demo video and animated tour

**Walkthrough (42 seconds, MP4):** dashboard (light + dark) → architecture → sample products → Outbox → Conversations → offline-test evidence → Ollama evidence → test results → quick start.

▶️ **[Watch / download the walkthrough](https://drive.google.com/file/d/1gos-vntMhyCvXAUHrigWhh3sO90B0W-L/view)** · [Direct MP4 link](https://drive.google.com/uc?export=view&id=1gos-vntMhyCvXAUHrigWhh3sO90B0W-L)

The repo also ships a full **7 min 24 s demo recording** (`video/demo-harvey-local-sales-agent.mp4`, [Drive copy](https://drive.google.com/file/d/1hdO8YvvLJVDa7XUZmj2AZjLlikgSlYeo/view)), and `docs/DEMO_SCRIPT.md` contains the shot-by-shot script for a 5–10 minute demo.

### Animated tour (GIF)

| |
|:---:|
| **Dashboard tour (project's own `docs/dashboard.gif`)** |
| <img src="https://drive.google.com/uc?export=view&id=1dFDzh8-rZMRWl0t7thnas8qbfdzhbTCf" alt="Sellbird dashboard animated tour" width="640" /> |

---

## Feature list A–Z

| Feature | What it does | Status |
|---|---|---|
| Business profile workflow | Builds a company profile from stored company facts (Ollama, or a labelled template when Ollama is down) | ✅ |
| Buying-signal classification | Rule-based classification on stored observations (e.g. `HIRING_ROLE: Admission Counsellor`) | ✅ |
| Dashboard (FastAPI) | Local web dashboard on `127.0.0.1:5555`, locked by a per-install token, loopback-only | ✅ |
| Dark / light themes | Dashboard ships light and dark themes plus an auto mode (see screenshots) | ✅ |
| Deterministic template fallback | Every workflow falls back to a clearly labelled template (`source: deterministic-template`) when Ollama is unavailable | ✅ |
| ICP generation | Per-product Ideal Customer Profile from `sellbird.yaml` (`products[].icp`) | ✅ |
| Inference logging | Every workflow result carries `workflow`, `model`, `source` and timestamp, appended to `data/inference_log.jsonl` and the `inference_log` table | ✅ |
| Local health endpoint | `GET /api/local-health` — Ollama reachable? model present? `paid_api_calls: 0` | ✅ |
| Multi-product config | 3 products in one config, schema migration v17 (`products` table, `product_id` columns) | ✅ |
| Offline acceptance test | `scripts/offline_test.py` — runs all 8 workflows with zero external HTTP; evidence written to `evidence/` | ✅ PASS (17 Nov 2026) |
| Ollama brain | `sellbird/ollama_brain.py` — local inference over HTTP (`think()` / `think_json()`), temperature 0, pre-warm, `trust_env=False` | ✅ |
| Personalised email drafting | Email under 75 words, grounded in stored facts + the problem statement, subject line first | ✅ |
| Problem statement workflow | Links a company's signals to one product | ✅ |
| Products endpoint | `GET /api/products` — catalogue + prospect counts per product | ✅ |
| Prospect research | Enrichment summary from stored notes only; nothing invented | ✅ |
| Prospect scoring | 0–100 per product: sector 20 + decision-maker 30 + reachable 25 + buying signal 25 (`sellbird/fit.py::product_fit`) | ✅ |
| Reply classification (rule-based) | Intents: interested / question / not_interested / opt_out / bounce / empty — **5/5 on the labelled sample replies** | ✅ |
| Seed sample data | `seed.py` — 3 products, 10 fictional prospects, 8 observations, 5 sample replies | ✅ |
| Conversations page | Reply threads in context, hand-back / close / reopen (upstream feature) | ⚠️ shown in project screenshots; not re-exercised for the fork |
| Desktop tray app | Menu-bar / tray app (macOS and Windows only, via pystray) | ⚠️ platform-limited; not exercised in the fork evidence |
| Email sending | Sending stays approval-gated (`channels.email.require_approval: true`); sample addresses are unverified guesses | ⚠️ sample emails are **never sent** |
| Full upstream test suite | 3,682 passed / 40 failed / 29 skipped on the build VM | ⚠️ 39 failures are pre-existing environment failures (verified against pristine upstream); 1 is an intentional fork break |
| Gmail integration | Upstream Gmail mailbox integration (code + tests retained) | ⚠️ not exercised by the fork workflows |
| LLM reply classification | Qwen3:0.6b as classifier with a strict few-shot prompt | ⚠️ only 2/5 in the full offline run — the rule-based classifier decides the final label; the LLM answer is recorded as a second opinion |
| MCP server | Upstream MCP server (`sellbird/mcp_server.py`, code + tests retained) | ⚠️ not exercised in the fork evidence |
| Microsoft 365 integration | Upstream Microsoft mailbox integration (code + tests retained) | ⚠️ not exercised by the fork workflows |
| Outbox (decisions desk) | Draft emails wait for human approval next to the evidence they were written from | ⚠️ shown in project screenshots; not re-exercised for the fork |
| Pipeline pages (Signals / Discover / Companies / Contacts / Campaigns) | Upstream prospecting pipeline with free discovery paths (OpenStreetMap/Overpass, DuckDuckGo/Bing fallback, DNS/MX-only email checks) | ⚠️ upstream feature set; the fork's offline test uses stored data and does not exercise live discovery |
| Qwen3:1.7b model option | Higher-accuracy local model (correct classification in the smoke test) | ⚠️ works, but 64.1 s cold and ~1,807 MiB RSS — effectively unworkable alongside FastAPI on the 7.7 GB build VM |
| Claude / Codex brain | Upstream subscription brain | ❌ not used in this fork — code retained, never selected; config defaults to `ollama` |
| `ollama pull` on the build VM | Model download via the Ollama registry | ❌ blocked on the original VM (registry token endpoint refused); models were installed by a manual manifest/blob method with SHA-256 verification instead |
| Paid integrations | Instantly, Reoon/ZeroBounce/Hunter, DataForSEO, Serper, Scavio, TrulyInbox, Precleared, Cloudflare | ❌ removed / disabled on purpose — keys removed from `.env.example`, paths never called by fork workflows |
| React frontend | — | ❌ not built (deliberate — upstream ships a working vanilla HTML/CSS/JS dashboard; see `docs/TECHNICAL.md`) |
| Scrapy | — | ❌ not used (deliberate — upstream scraping uses httpx + BeautifulSoup + Playwright) |

**Count: 34 features — ✅ 18 · ⚠️ 11 · ❌ 5**

---

## Screenshots and evidence cards

*Dashboard screenshots are the project's own, shipped in `docs/screenshots/`. The cards are renders of the project's own evidence files in `evidence/`. Click any image to open the full file.*

### Today — dashboard home
Four headline figures with 14-day trends, everything waiting on you, contacts by stage and collector runs. ✅ (project screenshot)

<a href="https://drive.google.com/file/d/12kVVo2x6WAHwTp0dRDzdx5FW3zlst6H9/view"><img src="https://drive.google.com/thumbnail?id=12kVVo2x6WAHwTp0dRDzdx5FW3zlst6H9&sz=w1280" alt="Today dashboard, light theme" width="880" /></a>

<a href="https://drive.google.com/file/d/1ztkINnZhJlURj5-SEdFlOagfRMnBzGb_/view"><img src="https://drive.google.com/thumbnail?id=1ztkINnZhJlURj5-SEdFlOagfRMnBzGb_&sz=w1280" alt="Today dashboard, dark theme" width="880" /></a>

### Outbox — the decisions desk
Each drafted email sits next to what the agent knew when it wrote it; nothing sends until a human approves. ⚠️ (project screenshot; not re-exercised for the fork)

<a href="https://drive.google.com/file/d/1XKHDQMLaYRfOXsJxZqKyVH-zf5AF98Lx/view"><img src="https://drive.google.com/thumbnail?id=1XKHDQMLaYRfOXsJxZqKyVH-zf5AF98Lx&sz=w1280" alt="Outbox, light theme" width="880" /></a>

<a href="https://drive.google.com/file/d/1Vuw3sOzf9drMtWGQ6qqRL3Wa8swWosgE/view"><img src="https://drive.google.com/thumbnail?id=1Vuw3sOzf9drMtWGQ6qqRL3Wa8swWosgE&sz=w1280" alt="Outbox, dark theme" width="880" /></a>

### Conversations
Every reply in the context of the emails that led to it; threads the agent cannot answer safely are handed to the human first. ⚠️ (project screenshot)

<a href="https://drive.google.com/file/d/1ln8KrdajFi5xO_JS8EEUJ4MQ6jY5wnfj/view"><img src="https://drive.google.com/thumbnail?id=1ln8KrdajFi5xO_JS8EEUJ4MQ6jY5wnfj&sz=w1280" alt="Conversations, light theme" width="880" /></a>

<a href="https://drive.google.com/file/d/1Q7rGvIHeQYtCd_4M-BQmgyKv04E9SYeE/view"><img src="https://drive.google.com/thumbnail?id=1Q7rGvIHeQYtCd_4M-BQmgyKv04E9SYeE&sz=w1280" alt="Conversations, dark theme" width="880" /></a>

### Evidence cards

#### Architecture
<a href="https://drive.google.com/file/d/1dDCwljS4qaWM4HDtE8bgoANdp5WQyNeU/view"><img src="https://drive.google.com/thumbnail?id=1dDCwljS4qaWM4HDtE8bgoANdp5WQyNeU&sz=w1280" alt="Architecture card" width="880" /></a>

#### Offline acceptance test — 8/8 PASS
<a href="https://drive.google.com/file/d/16uCEHZcadohoyOxxGI9lpHoNon9Qvcg2/view"><img src="https://drive.google.com/thumbnail?id=16uCEHZcadohoyOxxGI9lpHoNon9Qvcg2&sz=w1280" alt="Offline test evidence card" width="880" /></a>

#### Local inference — Ollama + Qwen3 measurements
<a href="https://drive.google.com/file/d/14Zr8MubtFA3gnaQ5Nem5xGB8cgrj-DHI/view"><img src="https://drive.google.com/thumbnail?id=14Zr8MubtFA3gnaQ5Nem5xGB8cgrj-DHI&sz=w1280" alt="Ollama evidence card" width="880" /></a>

#### Sample products and scoring
<a href="https://drive.google.com/file/d/1_Hz9lDaOlay9KcErKgCaxOxfqWGFJqE1/view"><img src="https://drive.google.com/thumbnail?id=1_Hz9lDaOlay9KcErKgCaxOxfqWGFJqE1&sz=w1280" alt="Sample products card" width="880" /></a>

#### Test results
<a href="https://drive.google.com/file/d/1qHSECvICXUV3LxnUhFBC7VuMNDqWLu4G/view"><img src="https://drive.google.com/thumbnail?id=1qHSECvICXUV3LxnUhFBC7VuMNDqWLu4G&sz=w1280" alt="Test results card" width="880" /></a>

#### Quick start
<a href="https://drive.google.com/file/d/1WtwKDCB_gK3QRjS_qn9HCzoe0P8XW_jm/view"><img src="https://drive.google.com/thumbnail?id=1WtwKDCB_gK3QRjS_qn9HCzoe0P8XW_jm&sz=w1280" alt="Quick start card" width="880" /></a>

---

## What works (verified 17 Nov 2026, project evidence)

| # | Item | Evidence |
|---|------|----------|
| 1 | All 8 workflows run offline | `evidence/offline-test-20261117-115935.md` — templates only, 8/8, verdict PASS, zero external HTTP |
| 2 | All 8 workflows with real local inference | `evidence/offline-test-20261117-115858.md` — `--use-ollama`, qwen3:0.6b, 8/8 in 5 min 17 s |
| 3 | Reply classification (rules) | 5/5 against the 5 labelled sample replies in both evidence runs |
| 4 | Per-product scoring differs per product | Same company scored 55 (school-erp), 55 (coaching-booking), 80 (college-attendance) in the offline evidence |
| 5 | Ollama server + models | Ollama 0.40.16 serving on localhost:11434; qwen3:0.6b (522 MB) and qwen3:1.7b (1.4 GB) installed, SHA-256-verified (`evidence/ollama-smoke-test.md`) |
| 6 | Real inference answers | `/api/generate` returned sensible answers for both models (verbatim outputs in the smoke-test evidence) |
| 7 | Fork test suite | 30 fork tests passed, 0 failed (`tests/test_ollama_brain.py`, `test_multi_product.py`, `test_offline.py`, `test_scoring.py`, `test_reply_llm.py`) |
| 8 | Zero paid APIs | `evidence/grep-paid-apis.txt` + `docs/COST_AND_DEPENDENCIES.md` — how to verify the zero-cost claim yourself |

## What does NOT work / partial (honest list)

| # | Item | Status | Detail |
|---|------|--------|--------|
| 1 | LLM reply classification (qwen3:0.6b) | ⚠️ | 2/5 in the full offline run; it answered `interested` for three different replies including an opt-out. Final labels stay correct because the **rules decide**; the LLM answer is kept as a recorded second opinion. Opt-out is a compliance label — a weak model must not override it. |
| 2 | Qwen3:0.6b classification with a loose prompt | ⚠️ | Called "Yes, please send pricing for 500 students." `needs info` (wrong). Mitigated with temperature 0 + a strict few-shot prompt + rule fallback. Expect terse, sometimes generic copy from a 0.6B model. |
| 3 | Qwen3:1.7b on the build VM | ⚠️ | Correct classification, but 64.1 s cold and ~1,807 MiB RSS — effectively unworkable alongside FastAPI on a 7.7 GB VM. Use it on stronger hardware (`scripts/hardware_check.py`). Keep exactly one model loaded. |
| 4 | `ollama pull` on the build VM | ❌ | Blocked (registry token endpoint refused). Models were installed by the manual manifest/blob method with SHA-256 verification — see `docs/SETUP.md`. Do not claim `ollama pull` works on that VM. |
| 5 | Full upstream test suite | ⚠️ | 3,682 passed / 40 failed. 39 failures are pre-existing environment failures (the VM's `NO_PROXY` breaks httpx proxy parsing; the same 39 fail on pristine upstream). 1 failure is intentional: the TrulyInbox affiliate-link test — the fork removes paid-service promotion on purpose. |
| 6 | Sample email sending | ❌ by design | Sample addresses are unverified guesses on `.test` domains and are **never sent to**. Sending in general stays approval-gated. |
| 7 | Paid services | ❌ removed | Instantly, Reoon/ZeroBounce/Hunter, DataForSEO, Serper, Scavio, TrulyInbox, Precleared, Cloudflare — keys removed, code paths never called by fork workflows. Only free paths remain. |
| 8 | Claude / Codex brain | ❌ not used | Code retained from upstream, never selected. The fork's config defaults to `ollama`. If you set `brain.provider: claude` yourself, upstream behaviour returns — this fork does not need it. |
| 9 | React frontend / Scrapy | ❌ not built | Deliberate gaps, documented in `docs/TECHNICAL.md`: the vanilla dashboard works, and httpx/BeautifulSoup/Playwright already cover scraping. |
| 10 | This README's verification basis | ⚠️ | Statuses rest on the project's own evidence files dated 17 Nov 2026 and its shipped screenshots. The app was not re-run for this README revision. |

---

## The 8 workflows

1. **Business profile** — `sellbird/local_sales.py::business_profile` — a profile from stored company facts.
2. **ICP generation** — per-product ICP from `sellbird.yaml` (`products[].icp`).
3. **Prospect research** — enrichment summary from stored notes only; nothing invented.
4. **Buying-signal classification** — rule-based on stored observations.
5. **Problem statement** — links the company's signals to one product.
6. **Personalised email** — under 75 words, grounded in stored facts + the problem statement; subject line first.
7. **Prospect scoring** — 0–100 per product: sector 20 + decision-maker 30 + reachable 25 + buying signal 25.
8. **Reply classification** — rule-based intents: interested / question / not_interested / opt_out / bounce / empty (LLM answer recorded as second opinion).

## Sample data

`seed.py` seeds **clearly labelled SAMPLE, fictional** data: 3 products, 10 prospects (all `.test` domains, e.g. `anita.sharma@sunrisepublic.test`), 8 observations, 5 sample replies. All sample emails have `email_status: guess` (unverified — never sent to).

| Product | For | Price |
|---|---|---|
| VidyaSetu School ERP (`school-erp`) | K-12 schools | Rs.4,999/mo |
| ClassBook Coaching Suite (`coaching-booking`) | Tuition / coaching centres | Rs.2,499/mo |
| CampusTrack Attendance & Payroll (`college-attendance`) | Small colleges | Rs.149/employee/mo |

## Dashboard pages

From `docs/dashboard.md` (upstream dashboard, retained): **Work** — Today, Outbox, Conversations · **Pipeline** — Signals, Discover, Companies, Contacts, Campaigns · **System** — Activity, Usage, Controls, Settings, Help. The fork adds `GET /api/local-health` and `GET /api/products`. The dashboard is token-locked and loopback-only; see `docs/dashboard.md` for the security model.

## Tech stack

- **Fork:** Python 3.11+, FastAPI + uvicorn dashboard, vanilla HTML/CSS/JS frontend (vendored fonts, works offline), SQLite via aiosqlite, httpx + BeautifulSoup + Playwright scraping, prompts in `prompts/`, playbooks in `skills/`.
- **Local AI:** Ollama (Qwen3:0.6b default; Qwen3 model licence: Apache 2.0).
- **Fork changes:** `sellbird/ollama_brain.py`, `sellbird/local_sales.py` (the 8 workflows), multi-product config + schema migration v17, `/api/local-health` and `/api/products`, `seed.py`, `scripts/offline_test.py`, `scripts/hardware_check.py`, `scripts/prewarm_model.py`.
- **Repo size:** 332 files, 86 Python modules in `sellbird/`, 119 test files.

## Run it locally

```bash
# 1. Python env (Python 3.11+; tested on 3.12)
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# 2. Ollama (one-time) — see docs/SETUP.md
ollama serve            # in one terminal
ollama pull qwen3:0.6b  # ~0.5 GB; qwen3:1.7b for 8-16 GB RAM, qwen3:4b for 16 GB+/GPU
python scripts/prewarm_model.py   # load the model once (~25 s cold) so the demo is warm

# 3. Seed the clearly-labelled SAMPLE data (fictional .test companies)
cp .env.example .env
python seed.py          # 3 products, 10 prospects, 8 observations, 5 sample replies

# 4. Run the offline acceptance test (no external HTTP at all)
python scripts/offline_test.py            # templates only
python scripts/offline_test.py --use-ollama   # real local inference, if Ollama is up

# 5. Dashboard
python -m sellbird dashboard   # http://127.0.0.1:5555 — try /api/local-health and /api/products
```

A Docker setup also exists (`Dockerfile`, `docker-compose.yml`, `docs/docker.md`).

## Docs

- `docs/SETUP.md` — Ollama install, model pull, hardware configs.
- `docs/TECHNICAL.md` — architecture, licences, what changed vs upstream, test-failure root causes.
- `docs/COST_AND_DEPENDENCIES.md` — zero-cost proof and how to verify it.
- `docs/OFFLINE_TEST.md` — the offline acceptance test + manual procedure.
- `docs/DEMO_SCRIPT.md` — shot-by-shot 5–10 min demo recording script.
- `docs/dashboard.md` — dashboard pages and the data model.
- `evidence/` — offline-test reports, Ollama smoke test, full pytest log.

## Author

**Amartya Kushwaha** — final-year B.Tech CSE (AI & ML), R.R. Institute of Modern Technology, Lucknow.
GitHub: [@iamartya15](https://github.com/iamartya15) · LinkedIn: [Amartya Kushwaha](https://www.linkedin.com/in/amartya-kushwaha-70204832b)

Upstream Sellbird by **ethanplusai** — see `NOTICE` and `docs/UPSTREAM_README.md`.

## License

GNU AGPL-3.0-only (upstream Sellbird 0.4.0; see [LICENSE](LICENSE) and `NOTICE`). This fork keeps the AGPL licence and upstream attribution; it is **not** re-licensed.

---

*Media in this README (dashboard screenshots from `docs/screenshots/`, the dashboard GIF, evidence cards rendered from `evidence/`, the 42-second walkthrough and the repo's own 7 min 24 s demo recording) is hosted in a [public Google Drive folder](https://drive.google.com/drive/folders/1qni7XLuvIcr40yaNee9bKhiyIXRJZjzC) because this repository's upload path does not accept image binaries. Feature status was verified against the project's evidence files dated 17 November 2026; anything not verified is marked ⚠️ or ❌ above instead of being claimed as working.*
