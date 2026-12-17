# Mayank Jain — Portfolio (3D Atrium)

**Backend & AI/ML Engineer · Bangalore, India · `Asia/Kolkata`**
- **🌐 Live 3D portfolio (start here):** https://mayankjain1815-commits.github.io/
- **🧠 Original AI/ML portfolio (Solar Atlas, live):** https://mayankjain1815-commits.github.io/ai-ml-portfolio/
- **📚 All 26 repos with full details:** https://mayankjain1815-commits.github.io/repo_viewer.html
- **🗂 Full history in one repo:** https://github.com/mayankjain1815-commits/ai-ml-portfolio (46 commits — every past commit preserved)
- **Email:** mayankjain1815@gmail.com
- **GitHub:** https://github.com/mayankjain1815-commits

This repo hosts a **3D WebGL atrium portfolio** (built from the [3d-atrium-portfolio-template](https://github.com/pavanjoshi914/3d-atrium-portfolio-template) by Pavan Joshi), customized for Mayank Jain. The atrium scene is the curated front door (4 featured slots); every repo below stays live and linked — nothing is removed.

- **Local preview:** `python3 serve.py` → http://127.0.0.1:8779/ (SPA fallback enabled)
- **Content source:** `portfolio.config.json` → re-apply with `node scripts/apply-config.mjs`
- **All prior commits preserved:** this repo is a clone of the original `ai-ml-portfolio` with the frontend swapped to the Atrium build, so commit history stays continuous.

---

## Featured on the atrium landing page (4 visual slots)

| Slot | Project | Language | What it is | Live / source |
|------|---------|----------|------------|---------------|
| `btq` | **OmniRoute** | TypeScript | Unified AI proxy/router across 291 LLM providers, automatic fallback, quota pooling, cost control, ~1.53B free tokens/month budgeting. | github.com/mayankjain1815-commits/OmniRoute |
| `shield-tower` | **Strix** | Python | AI-powered security agent that scans codebases and PRs for vulnerabilities in CI/CD (agent-driven, not regex walls). | github.com/mayankjain1815-commits/strix |
| `bynar` | **sih-main (SIH 2026)** | Python / FastAPI / React / XGBoost | District-level weather forecast verification with SHAP explanations — SIH 2026 PS 26079, national round. | github.com/mayankjain1815-commits/sih-main (fork of upstream Bhushan2318/sih-main) |
| `map` | **AI/ML Portfolio (source)** | Python / Flask / pytest / Node 22 / React | Eight self-contained AI/ML projects + Flask Word Atlas API, offline-first demos, 254 tests, CI. | github.com/mayankjain1815-commits/ai-ml-portfolio |

> The template has 4 visual slots (`btq`, `shield-tower`, `bynar`, `map`). The full repo list (all 26 public repos) and per-repo frontend/backend/architecture details are below.

---

## All public repositories — frontend, backend & architecture

Below is every public repo under `mayankjain1815-commits` plus the team SIH repo, with accurate language, license, stars, last activity, and a short architecture summary.

### AI/ML portfolio (this repo's origin) — `ai-ml-portfolio`

Eight self-contained AI/ML projects built from scratch (no langchain, no Streamlit, no SDK wrappers), offline-first demo mode with real Gemini upgrade path, 254 tests, CI on Python 3.13.

**Backend:** Flask Word Atlas API (`backend/word_atlas`) — deterministic 33-world layout, read-only API, embedded offline JSON fallback, cross-system search, aurora-neon theme. Runs `python -m word_atlas` on port 5110.
**Frontend:** `index.html` — previously an Action Spiral / solar-system canvas; now replaced by this 3D Atrium site. The eight projects each have their own tiny frontend where relevant.

| # | Project (folder) | Stack | Port | What it does | Architecture |
|---|------------------|-------|------|--------------|--------------|
| 01 | `01-orbit-voice-assistant` | Python, Flask, Web Speech API | 5101 | Voice-first browser assistant: mic/text in, spoken replies out, ReAct tool loop over a safe tool registry (calculator via `ast`, notes, file read, app allowlist). | Browser (Web Speech) → Flask `POST /api/chat` → deterministic `DemoBrain` (intent → slots → tool dispatch) or Gemini ReAct loop → tools (`ast`-whitelisted calculator, allowlisted `read_file`/`open_app`) → JSON notes persisted to `runs/notes.json`. Demo and LLM brains share one pipeline; honest fallback on failure. |
| 02 | `02-crew-engine` | Python | — | From-scratch multi-agent framework: sequential, supervisor, reflective crews on a shared blackboard. | Blackboard shared memory (cited facts + messages + artifacts); agents never talk directly, only post to the board; JSON tool-calling loop; deterministic demo brains (source-cited extraction, 4-axis rubric critic) or Gemini upgrade; `--trace` audit log. |
| 03 | `03-rag-studio` | Python | — | RAG built by hand: chunk → TF-IDF or Gemini embedding index → retrieve (cosine + MMR) → answer with `[n]` citations → eval (recall@k, MRR, faithfulness, latency). | Boundary-aware chunker with provenance; two interchangeable index modes (offline TF-IDF vs Gemini dense); query rewriting (offline thesaurus / online Gemini); MMR re-ranking; interactive REPL chat; eval harness writing `evals/report.json`. |
| 04 | `04-model-watch` | Python, Flask, matplotlib | 5104 | MLOps monitoring: PSI + KS drift detection by hand, versioned model registry, 60-day production simulation, alert dedup, Flask dashboard. | Train side (logistic regression vs random forest, ROC-AUC winner, pickled + SHA-256 manifest) → simulate side (normal → covariate drift → concept drift, labels 2 days late) → detect side (PSI vs training quantiles, KS from empirical CDFs, `ok/warn/alert`, sliding 14-day slope) → Flask dashboard + JSON APIs + CLI report. |
| 05 | `05-skill-forge` | Python | — | Agent skills system: `SKILL.md` playbooks, list/search/pick/pack/run/install, token-budget prompt packing visible. | Selector (keyword/LLM) → packer (token budget) → runner (action/LLM); 9 skills (6 executable + 3 model-guided); `install` upgrades built-in namesakes. |
| 06 | `06-gh-activity-forge` | Python | — | Generates realistic GitHub contribution years as hand-rendered SVG (GitHub's exact 5-green palette), with opt-in warned fake-commit emitter. | CLI (argparse) → profile generator (random/streak/custom, seed-reproducible) → hand SVG renderer (53×7 cells, tooltips, legend) → artifacts (`contribution.svg`, `activity.json`, `summary.md`, `report.html`); `--emit-git-script` writes backdated `--allow-empty` commits with warning header. |
| 07 | `07-disaster-watch` | Python, Flask | 5107 | Forecast-driven disaster monitoring: rule-weighted risk scoring (flood/cyclone/heat/storm), dedup alerts, authority dashboard. | `forecast_gen` → `risk_model` (weighted thresholds → risk index 0–100, levels low/moderate/high/critical) → `alert_engine` (threshold-crossing, dedup by area+type) → `incident_log` → Flask dashboard with live panels + JSON APIs. |
| 08 | `08-sentinel-iot` | Node 22, Express 5, `node:sqlite`, `ws`, React 19, Vite 7, Leaflet | 5108 / 5109 | End-to-end IoT early-warning for 3-node ESP32/LoRa network: telemetry → risk engine → alerts → command console (acknowledge, evacuate, siren test). | ESP32 → LoRa gateway → HTTP POST / WebSocket → validation → SQLite → deterministic risk engine (flood/landslide/AQI/heat, terrain weighting, compound-hazard bonus, SOS override) → alert dedup/escalation/auto-resolution → WebSocket snapshot push + REST fallback → Leaflet offline vector map → authority console + immutable incident audit log + CSV export. |

### Standalone repositories

| Repo | Language | License | Stars | What it is | Architecture |
|------|----------|---------|-------|------------|--------------|
| **OmniRoute** | TypeScript | MIT | 7 | Unified AI proxy/router: one OpenAI-compatible endpoint across 291 providers / 516 models, auto-fallback, quota pooling, cost control, ~1.53B free-token budgeting. | RTK + Caveman stacked compression (15–95% token savings, ~89% avg); 43 provider pools; live `/dashboard/free-tiers` used/remaining; pool-dedupe methodology audited biweekly; 19 routing strategies. |
| **Strix** | Python | Apache 2.0 | 5 | AI-powered security agent scanning codebases/PRs for vulnerabilities in CI/CD. | Agent-driven pentesting: reconnaissance → exploitation → validation via real PoCs (not regex false positives); multi-agent orchestration; GitHub Actions CI/CD integration. Upstream original: usestrix/strix (strix.ai). |
| **Agent-Memory-Guard** | Python | Apache 2.0 | 5 | Runtime defense against AI memory poisoning that survives context resets. | Memory writes treated as untrusted boundary; poisoning detection after reset; explicit, testable offline policy decisions. |
| **Agent-Wallet-SDK** | TypeScript | MIT | 5 | Non-custodial multi-chain financial SDK for autonomous AI agents. | Agent-safe wallet primitives (no custody handoff); multi-chain interface behind one SDK surface; guard rails in the API itself. |
| **CITADEL** | JavaScript | MIT | 5 | Open-source operating layer for Claude Code / OpenAI Codex — routes and hardens agent requests against real repos. | Agent requests routed through one hardened control plane; pre-execution checks against the real repository; dependency/workflow alerts guarded in CI. |
| **CleanConnect** | JavaScript | MIT | 1 | Verified waste collection: QR + GPS pickup verification, Civic Points, driver routes, admin analytics. | Pickup proof → civic reward loop; driver routes + admin analytics share one data model. |
| **Doclify** | Python | AGPL-3.0 | 5 | AI agent that documents codebases by scanning and building per-file structured context. | AST-based repo scan; per-file structured context generated from real code (not guessed prose); inspectable, versionable output. |
| **Feature-Engine** | Python | BSD-3-Clause | 6 | Python feature-engineering transformers for ML pipelines. | Composable transformers; explicit (not hidden) selection; library-first, usable outside its motivating demo. |
| **jarvis-mac** | Python | — | 1 | Local assistant experiments for macOS. | Agent loops against desktop context; code-is-documentation. |
| **Marketinsight** | Python | GPL-3.0 | 5 | Conversational stock-market analysis over financial data. | Retrieval + reasoning layer explaining each insight; source shown behind every insight. |
| **MirrorGPT** | Python | — | 5 | Personalized agent mirroring user's facts, speaking style, voice. | Agent profile from user facts/style; voice + text on one pipeline; deterministic fallback with no key. |
| **Movie-Recommendation-System** | Jupyter Notebook | GPL-3.0 | 6 | Personalized movie suggestions from interaction history. | Classic recommendation notebook; data-to-product bridge. |
| **n8n** | TypeScript | Other | 4 | Self-hosted AI agent/workflow platform (clone maintained independently). | Workflow automation with AI agents; self-hosted or cloud. |
| **Next-Role** | Python | MIT | 5 | CV + job description → tailored resume, interview prep, day-of battlecard. | Role context retrieved before drafting; one grounded context bundle → resume + prep + battlecard. |
| **sentinel-iot-disaster-command** | JavaScript | — | 1 | Standalone IoT early-warning command repo (upstream of portfolio project 08). | Three-node ESP32/LoRa early-warning concept; companion to portfolio 08 (bug fixes live in portfolio copy). |
| **ShoppingGPT** | HTML | MIT | 4 | AI shopping assistant with natural-language flow. | Intent → action in a small frontend; deliberately simple and readable. |
| **sih-main** | Python | — | 5 | District-level weather forecast verification with SHAP (SIH 2026 PS 26079, MoES). | **Fork of upstream `Bhushan2318/sih-main` (MIT, Python)** — synced to upstream `28fc079`. XGBoost + FastAPI + React; explains where/why forecasts bust; SHAP explainability. |
| **strix** | Python | Apache 2.0 | 5 | (See Standalone — AI security scanning agent.) | Agent-driven code/PR vulnerability scanning in CI/CD pipelines. |
| **Synapse** | Python | GPL-3.0 | 4 | Daily news/content aggregation (independently maintained clone). | Signal processing over messy real-world feeds; aggregated daily view. |
| **TrustBoost-PII-Sanitizer** | HTML | MIT | 6 | PII inspection layer between agents and LLMs. | Sits on agent→model boundary; detects + sanitizes raw PII before egress; simple-to-describe, hard-to-skip safety rule. |
| **mayankjain1815-commits** | — | MIT | 6 | Profile README: TypeScript AI infrastructure, agents, tooling; inline aurora-neon WebP showcases; live shields.io badges querying GitHub. | Markdown + shields.io; aurora palette carried from portfolio into profile. |
| **aera-1** | SystemVerilog | — | 1 | Open AI-native 6G PHY receive tile — model to bit-exact RTL to measured sky130 area. | PHY receive tile RTL; AI-native 6G physical layer. |

### Upstream note — `sih-main` (SIH 2026)

`mayankjain1815-commits/sih-main` is a **fork of `Bhushan2318/sih-main`** (the upstream original, MIT licensed, Python). I synced mayank's fork to upstream commit `28fc079` so it tracks the original. It covers SIH 2026 problem statement 26079 (Ministry of Earth Sciences / NCMRWF): district-level weather forecast bust prediction with XGBoost + FastAPI + React, explained via SHAP, selected for the national round.

---

## How to run everything

**Atrium portfolio (this repo, landing page):**
```bash
python3 serve.py          # http://127.0.0.1:8779/
```

**Word Atlas backend (Flask API, preserved in `backend/`):**
```bash
cd backend
python -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m word_atlas   # http://127.0.0.1:5110
.venv/bin/python -m pytest -q    # offline tests
```

**Any AI/ML project (01–07, offline, no key needed):**
```bash
cd 01-orbit-voice-assistant && ../.venv/bin/python -m pytest -q
../.venv/bin/python -m orbit_voice_assistant   # port 5101
# e.g. model watch dashboard: ../.venv/bin/python -m model_watch dashboard   # port 5104
# e.g. disaster watch:  ../.venv/bin/python -m disaster_watch dashboard      # port 5107
```

**SENTINEL IoT (project 08, Node 22+):**
```bash
cd 08-sentinel-iot && npm ci && npm test && npm run dev   # ports 5108 / 5109
```

**Real LLM mode (optional, any Python project):**
```bash
cp .env.example .env   # set GEMINI_API_KEY
```

---

## Commit history & continuity

This repo is a clone of `ai-ml-portfolio` with the frontend replaced by the 3D Atrium build. **All prior commits are preserved** and the Atrium changes are added on top — so your GitHub contribution graph and commit history stay continuous (nothing was reset or removed).

`REPO_AUDIT.md` remains untracked (not committed), per policy. No license was added to this customized content beyond the template's existing MIT `LICENSE`.

---

## License & attribution

- Customized site content: © Mayank Jain.
- 3D Atrium template: MIT (see `LICENSE`, originally from pavanjoshi914/3d-atrium-portfolio-template).
- Individual projects carry their own licenses (listed in the table above).

---

## Live portfolio

**Live 3D Atrium:** https://mayankjain1815-commits.github.io/  
**All 26 repos (grouped, full frontend/backend/architecture):** https://mayankjain1815-commits.github.io/repo_viewer.html

The site is published from `mayankjain1815-commits/mayankjain1815-commits.github.io` (built static output). The source of truth for config, repo data and the viewer is `mayankjain1815-commits/mayank-portfolio-3d-atrium`. A user-page repo is used instead of a project Pages path so the built site's root-relative assets and routes (`/about`, `/work/:slug`) resolve correctly.

**Local (full working condition):**
```bash
python3 serve.py                 # http://127.0.0.1:8779/  (Atrium + repo viewer)
python3 backend/server_8780.py   # http://127.0.0.1:8780  (optional JSON API)
```

> GitHub profile/repo READMEs cannot execute the Three.js scene. The hosted site and the local server above are the working Atrium; READMEs are the authoritative text/JSON backup.

## Backend API (detailed repo data, no guessing)

Serves `repo_details.json` (keep it updated when repos change):

```bash
cd backend
python3 server.py   # http://127.0.0.1:8778
```

- `GET /api/health`
- `GET /api/featured` — the 4 Atrium slots (OmniRoute, Strix, sih-main, AI/ML Portfolio) with full fields
- `GET /api/repos` — featured list + note
- `GET /api/repo/<slug>` — e.g. `/api/repo/OmniRoute`, `/api/repo/strix`, `/api/repo/sih-main`, `/api/repo/ai-ml-portfolio`

**Data contract (what you get per repo):** `title`, `repo`, `url`, `upstream` (if any), `language`, `license`, `stars`, `forks`, `topics`, `summary`, `frontend`, `backend`, `architecture`, `how_to_run`, plus `slot` context. Update `repo_details.json` whenever GitHub stats or project details change so the Atrium never shows stale/wrong info.
