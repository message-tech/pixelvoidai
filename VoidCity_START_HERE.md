# START HERE — VoidCity Google AI Studio Upload & Build Guide

**What this pack is:** the complete architecture, system design, validated JSON contracts, verified parameter tables, controllable Method Registry specification, research/falsification gates, UI design system, interactive architecture diagrams, and a staged set of copy-paste prompts to have **Google AI Studio** build **VoidCity** for you — **one solid Piece at a time**.

This pack does **not** contain the application itself. That is deliberate: you asked for a rock-solid master prompt and system design pack that you will hand to Google AI Studio to build.

**Independent architecture judgment included (`03_ARCHITECTURE_AUDIT.md`):** We did not blindly accept the other AI's architecture mapping. We audited it against your original VoidCity idea and against the political-economic simulator we actually built — **keeping the sound math** (observable-preserving LOD reduction, SFC `BigInt` + RK4 + anchored-softplus `M2` on public debt, `A_ijk` demand-conserving flows, Kuran/Granovetter/SIR dynamics, unclipped ACI & Beta-Bernoulli calibration) while fixing six structural weaknesses: (1) replacing the horizontal "repo adapter museum" and Method-Matrix-only coupling with **one closed causal loop** (`worldCoordinator` P0–P9 phase DAG) where simulators plug into **Mechanism Slots**; (2) adding deterministic `keyedTrait` identity persistence and stratified exact histogram decompression so zooming never re-randomizes citizens; (3) separating `EXACT` (`tol=0`) vs `DISTRIBUTIONAL` (`tol>0`) reconciliation so Gini is never falsely claimed lossless; (4) replacing post-hoc money rescaling with a **Quantity-In / Money-Out SFC bridge** plus `apply_tick` replayable remote journal and competitive-lobby trust fence; (5) separating live `IN_LOOP_SOLVER` binding from `COMPARISON_ONLY` runs, and linking heavy Python/Rust models via "compile offline → lookup table online" response packs; (6) sourcing the canonical 16 legacy Acts from `js/legacy_acts.js` (SS 1935 → **CHIPS 2022**) instead of a guessed list. A new fourth diagram `diagrams/coupled-city-loop.html` (+ light/dark PNGs) visualizes the judged loop and passed the same Archify showcase and browser checks.

---

## 1. The Architecture in 60 Seconds (What AI Studio Will Build)

VoidCity synthesizes your research threads using the **end of each thread as authoritative**:

- **Political-economic core (PoliSim v1.0):** H vs H0 falsification framing, **4 Explicit Ledgers** (Fiscal SFC, Belief & Narrative, Preference Falsification / Kuran gap, Structural / Turchin-Dalio-Polarization) that are **never collapsed into one scalar score**, Sub-hypotheses **A–F** with equal-weight `[PASS]` / `[KILL]` badges and Notable Contradictions, and SHA-256 pre-registration locked on the first simulation step before results are known.
- **Solid SFC base:** double-entry accounting in integer `BigInt` cents (exact `0n` residual or atomic rollback — zero floating-point money drift). `r_eff` computed on **public debt held by the public**, never gross debt (except memo column and `M0_LEGACY` control). Primary balance separated from net interest (`no double-count`). Fixed-step **RK4** on continuous rates (`r_cont = ln(1 + r_ann/100)`) with sub-cent carry accumulators so weekly, monthly, and quarterly cadences agree within `≤ 1e-5` pp.
- **VoidCity spatial layer + Bidirectional LOD:** pixel-void city ("nothing is decorative — everything visible is simulated") with bidirectional compression/decompression `C_ℓ`/`D_ℓ` obeying **"always there, never there"**: followed agent `a*` is bit-exact at every zoom level, integer cohort weights always sum to exact population (`Σ weight === N`), `SUSPENDED` suspends individual pathfinding/rendering only while cluster SFC and belief updates continue. Render layers `R0`–`R12` (13 layers) namespaced separately from cluster levels `H0`–`H5` and LOD states (`ACTIVE`, `COMPRESSED`, `FOLLOWED`, `SUSPENDED`).
- **Festival Simulator:** 7 festival types, `SCHEDULED → ACTIVE → AFTERMATH` lifecycle (then archived to history), ingress/egress queues and crush risk, municipal BigInt costs and VAT receipts, Kuran preference revelation with exact signs (`permissive` closes gap, `crackdown` backfires by raising latent gap, `spontaneous` emerges from Granovetter critical mass — never scripted dates).
- **Every researched method is controllable:** one `MethodRegistry` of `MethodDescriptor`s across **12 domains**, each with bounded `ParamSpec` sliders/knobs (server-enforced `[min, max]`, HTTP `422` on violations), `control_levers`, `granularity_knobs`, declared `fallback_method_id`, and an **honest execution-locus badge**:
  - `in_process_ts` — runs natively in TypeScript inside Node 1.
  - `remote_worker` — runs on your local Python machine or Workbench via signed bridge job tickets; never faked with TS numbers labeled "Diffrax" or "ASSUME". If remote times out, fallback is labeled `is_fallback: true` (`origin: "fallback_ts"`).
  - `offline_artifact` — heavy ensembles (TreeFARMS/STreeD, Lean 4, 10,000-run sweeps) run offline on your machine / Google Co-Scientist Workbench and are imported as hash-verified JSON packs.
- **Three-Speed Two-Node/Three-Node topology:**
  - **Node 1 (Cloud App, Google AI Studio):** single Node/TypeScript service listening on `0.0.0.0:3000` (dev Vite middlewareMode inside Express; prod `vite build` + bundled ESM server), REST + SSE + **MCP v2 Streamable HTTP at `/api/mcp`** (7 tools, Bearer seat tokens).
  - **Node 2 (Cloudflare Hub + your local machine):** Hub `https://hybrid-agent-gateway.message-0ad.workers.dev` plus local bridge daemon `local_bridge_agent.py` (pure Python stdlib, HMAC-signed requests, reads secrets from your own environment variables) for local LLMs, Python engines (`electoral-sim`, `futuresim`, `StatsForecast` ETS/ARIMA, `SUMO`, `ASSUME`, `∂ABM/Diffrax`) and local TreeFARMS/STreeD runs.
  - **Node 3 (Google Co-Scientist Workbench):** large pre-registered parameter sweeps (`PREREG_A`–`D`), Diffrax calibration, Lean 4 proofs, TreeFARMS/STreeD reverse-tree packs — returning artifacts through `push_calibration_pack` / `push_decision_tree` into Axis A/B/C fail-closed quarantine and operator safe check-in (`STAGED_PENDING_CHECK_IN`, never auto-promoted).
- **Multiplayer & AI Arena:** `SOLO_SANDBOX` (instant offline solo), `SHARED_WORLD_100` (10/25/50/100 cities with claimable mayor seats and physical `R11` inter-city trade/power/rail shipments you can follow), and `ASYMMETRIC_REGIME_5` (Fork C institutional seats `president`, `technocracy`, `capital`, `labor`, `media` with different levers and side-by-side victory metrics). Canonical intent ordering independent of network arrival, idempotency keys, deterministic replay digests. External AIs plug in via REST, SSE stream tickets, or MCP.

---

## 2. What Is Inside the ZIP (`VoidCity_AIStudio_Upload_Pack.zip`)

Unzipped, every file sits at the ZIP root:

```
00_MASTER_PROMPT.md                        ← Main prompt: paste this FIRST for Piece 1
START_HERE.md                              ← This guide (for you, not required reading for AI)
01_SYSTEM_DESIGN.md                        ← Deep system design, math, routes, security, perf, risks (+ §18 binding loop)
03_ARCHITECTURE_AUDIT.md                   ← Architecture judgment (keep/fix/reject table) & coupled loop spec
02_DESIGN_SYSTEM.md                        ← "Living Blueprint in the Void" UI tokens & 8-tab specs
prompts/
  Piece-1-Foundation-SFC-Bridge.md         ← Optional standalone Piece 1 prompt (alt entry point)
  Piece-2-VoidCity-Spatial-LOD-Port.md     ← Paste AFTER Piece 1 is green & committed
  Piece-3-PoliSim-4Ledgers-Festival-Narrative.md
  Piece-4-Method-Matrix-Tensor-LiveData.md
  Piece-5-Arena-MCP-SharedWorld-100.md
  Piece-6-Workbench-Trees-Flywheel-Hardening.md
schemas/
  voidcity.schema.json                     ← 31 Draft 2020-12 contracts (validated pos/neg samples)
reference/
  PARAMETERS_QUARTERLY.json                ← Tensor drop-in rows + Slice 0 M2 constants + tiers/flags
  RESEARCH_GATES_AND_TESTS.md              ← H/H0, A–F gates, I1–I10, G1–G8, Axis A/B/C, 10 failure tests
  METHOD_REGISTRY_SPEC.md                  ← All domains, methods, ParamSpec bounds & fallbacks
  V082_PORT_AND_CORPUS_MANIFEST.md          ← Keep/port/delete map from v0.8.2 + AST import contract
  REPO_AND_LICENSE_FENCES.md               ← Runtime/repo boundaries, licenses, DDF flywheel layers
diagrams/
  voidcity-architecture.html               ← Interactive architecture map (dark/light, pan/zoom, export)
  lod-zoom-protocol.html                   ← Interactive LOD zoom & fail-closed rollback workflow
  turn-resolution.html                     ← Interactive turn-resolution & narrative sifter sequence
  voidcity-architecture-light.png          ← Clean native exports (light + dark for each diagram)
  voidcity-architecture-dark.png
  lod-zoom-protocol-light.png
  lod-zoom-protocol-dark.png
  turn-resolution-light.png
  turn-resolution-dark.png
  coupled-city-loop.html                   ← NEW: judged closed causal loop & mechanism-slot diagram
  coupled-city-loop-light.png
  coupled-city-loop-dark.png
  specs/                                   ← Exact frozen Archify JSON specs used to render diagrams (4 specs)
SHA256SUMS.txt                             ← SHA-256 of every file in this ZIP (verify integrity)
```

---

## 3. Five-Minute Google AI Studio Setup — Choose Path A or Path B

### Path A — Direct ZIP Upload in AI Studio Build (Fastest to try)

1. Open **Google AI Studio → Build → Web App** (or **Gemini API → Build**) in a **new empty project**.
2. In the chat box, click **Attach / Upload** and attach **`VoidCity_AIStudio_Upload_Pack.zip`**.
   - Also open `00_MASTER_PROMPT.md` locally in a text editor, copy its **entire contents**, and paste it as your message text. (Attaching the ZIP alone is not enough — AI Studio's builder works best when the prompt is directly in the message and the ZIP is attached as reference files.)
3. Send. AI Studio will extract/ingest the pack, read `00_MASTER_PROMPT.md` §0 (it copies `schemas/` and `reference/` into place and `prompts/` into `docs/spec/prompts/`), and start **Piece 1**.
4. **Verify files actually landed in the project workspace:** in AI Studio's file tree (or via Build chat), check that `schemas/voidcity.schema.json`, `reference/PARAMETERS_QUARTERLY.json`, `03_ARCHITECTURE_AUDIT.md`, and `00_MASTER_PROMPT.md` (root or `docs/spec/`) exist. If AI Studio only treated ZIP contents as chat context and did not write them to the workspace, tell it:
   > "Write all files from the attached `VoidCity_AIStudio_Upload_Pack.zip` into the project workspace following §0 item 3 of `00_MASTER_PROMPT.md` (schemas/ and reference/ at root, markdown specs into docs/spec/, prompts into docs/spec/prompts/, PNGs into public/architecture/ and docs/spec/diagrams/). Do not write app code until they exist on disk."
5. Link GitHub immediately after Piece 1 starts or finishes: **Settings → GitHub → Connect** to a fresh repository, and create/work on branch **`voidcity-v1`** (never `main`).

### Path B — Pre-Extract to GitHub Branch `voidcity-v1`, Then Link AI Studio (Recommended for 6-Piece builds)

This is the most reliable path for long multi-Piece sessions because every reference doc, prompt, and schema is physically in the repo and survives context compaction.

1. Unzip `VoidCity_AIStudio_Upload_Pack.zip` on your computer into a new folder (or into a **new** GitHub repository).
2. Create a fresh GitHub repository (e.g. `voidcity-sim`) and push this pack on branch **`voidcity-v1`**:
   ```bash
   git init
   git checkout -b voidcity-v1
   git add .
   git commit -m "VoidCity build specification pack v1"
   git branch -M voidcity-v1
   git remote add origin https://github.com/YOUR_USER/voidcity-sim.git
   git push -u origin voidcity-v1
   ```
   - If pushing into an existing PoliSim repo, **always** create/checkout branch `voidcity-v1` first. **Never commit to `main`** and **never write to `pjrny/DBE_V0`** (that repo is read-only by rule).
3. In Google AI Studio Build, open your app → **Settings → GitHub** and import/link that repo and branch (or create a fresh app and connect the repo). Confirm `00_MASTER_PROMPT.md` and `schemas/voidcity.schema.json` appear in the workspace file tree.
4. Paste the full contents of `00_MASTER_PROMPT.md` into the Build chat. Send.

> **Verify pack integrity locally (optional):**
> - macOS/Linux: inside the unzipped folder run `sha256sum -c SHA256SUMS.txt` (macOS without GNU coreutils: `shasum -a 256 -c SHA256SUMS.txt`).
> - Windows PowerShell: `Get-FileHash .\00_MASTER_PROMPT.md -Algorithm SHA256` and compare with the matching line in `SHA256SUMS.txt` (or outside the ZIP, verify `Get-FileHash .\VoidCity_AIStudio_Upload_Pack.zip` matches the `.sha256` sidecar file).

---

## 4. Running the 6 Pieces Without Truncation (The Golden Loop)

VoidCity is large. Trying to build it all in one AI Studio response causes truncated files and fake placeholder stubs. The pack prevents this by splitting the build into **6 gated Pieces**.

For **each** Piece (1 → 2 → 3 → 4 → 5 → 6), follow this exact loop:

1. **Send one prompt:**
   - Piece 1: `00_MASTER_PROMPT.md` (it executes Piece 1 immediately).
   - Pieces 2–6: copy the entire contents of the matching file in `prompts/` (also at `docs/spec/prompts/` inside the built app).
2. **Let AI Studio finish completely.** If it stops mid-way or says it reached output limits, paste this continuation nudge:
   > "Continue finishing the current Piece ONLY. Do not start the next Piece. Complete every half-written file you touched so `npm run typecheck` passes with 0 errors, then run `npm test`, `npm run build`, and `npm run smoke` and show me the real exit codes and pass/fail counts."
3. **Check the four gates yourself in AI Studio's terminal / Build preview** (or ask AI Studio to run them and paste output):
   - `npm run typecheck` → 0 TypeScript errors
   - `npm test` → 100% pass (Piece N tests + all earlier Pieces' tests)
   - `npm run build` → clean client + server bundle
   - `npm run smoke` → built server boots on `0.0.0.0:3000`, health and routes respond, exits 0
4. **Click around the live Preview on port 3000** (not just read the chat summary):
   - After Piece 1: map renders, Ledger 1 numbers advance when you click Advance Quarter, M0 vs M2 40-quarter fiscal comparison draws real lines, VAT swap locks income tax, self-test buttons return real numbers, Bridge tab lets you save session keys and download `local_bridge_agent.py`.
   - After Piece 2: zoom in/out changes district LOD states, Follow Mode locks a pixel agent without losing exact position, all 16 legacy Acts enact/repeal.
   - After Piece 3: all 4 ledgers update live, all 6 presets run, Festivals schedule and change `L_t` with posture-correct signs, storylets appear even with no Gemini key (offline QBN).
   - After Piece 4: all 12 Method Matrix domains have live parameter sliders and comparison runs; anti-leakage test buttons block 2026 data in 2008.
   - After Piece 5: AI seats run (with persona fallback badges if no API key), "Plug In Your AI" shows working curl/Python/ADK snippets and `/api/mcp` responds, `SHARED_WORLD_100` and `ASYMMETRIC_REGIME_5` lobbies are playable.
   - After Piece 6: pre-registration locks on first step and returns 423 after, tree viewer + Rashomon switcher works, Mode 1 Red-Team and Mode 2 Forecaster run separately, calibration packs stage for approval instead of auto-applying.
5. **Commit to GitHub branch `voidcity-v1` via Settings → GitHub** (commit message like `Piece 2 complete - LOD and follow green`). Only then paste the next Piece's prompt.

---

## 5. How Your Uploaded Monorepo & Flywheel Archives Fit With This Pack (And What to Upload Where)

You assembled a large combined build. Here is how each piece lands safely relative to VoidCity and Google AI Studio:

| Your archive / folder | What is inside it | Where to keep it & how VoidCity uses it |
|---|---|---|
| `combined-sim-repo-v2.zip` (**8,354 files, 58.51 MB**) | Public simulation monorepo bundling `polisim-game/` (W50-upgraded), `forecast-sim-event/`, `assume/`, `scikit-agent/`, `arbora-city/`, `micropolis-js/`, `simulopolis/`. | **Keep extracted on your local machine (Node 2), not uploaded whole to AI Studio.** 58.51 MB / 8,354 files with Python, Rust, and C++ code cannot run inside AI Studio's Node 1 container and will swamp its context. Connect local Python engines via `local_bridge_agent.py` instead. |
| `polisim-game/` inside that monorepo | Vanilla JS/HTML/CSS + CSV, **upgraded** with `PoliSim-DBE-Game-feature-2026-W50-calibration-observatory.zip`: all **71 base files identical** + **971 strictly additive files** (1,042 total; LICENSE included). Additions include `MATH_AND_LOGIC.md`, `NEXT_VERSION_ROADMAP.md`, `audit_vice.js`, and `game/audits/`. | Use **only curated literal data** (Act definitions, parameter/compass JSON, CSV tables — a few MB max) in `corpus-inbox/`. `MATH_AND_LOGIC.md` & `NEXT_VERSION_ROADMAP.md` serve as math cross-checks for AI Studio. `game/observatory/` & `game/audits/` gate JSONs feed promotion gates. Never paste `ui.js`/`engine.js`/`audit_vice.js` into Node 1 runtime. |
| `public-dynamic-discovery-flywheel.zip` (**780 files, 2.11 MB**) | Curated DDF `fw-2026-12-09-r2` (**735 files** with `LICENSE` + `EXPORT-MANIFEST.md`) + **44 new `feedback/` files** from `feedback-v1-source.zip` (306/307 shared files identical). Versus your private `discovery-flywheel-main`: 247 match, 53 modified, 435 public-only, **16 private-only**. | Public-safe flywheel baseline on local machine / Workbench. Links into VoidCity's `FlywheelArtifactLink` registry as JSON artifacts with SHA-256 verification. Keep the **16 private-only** files out of public repos. |
| `discovery-flywheel-private-addons.zip` (**167 files, 12.44 MB**) | 5 private bundles: `Muse-Taxonomy-1.0.0-Addendum.zip` (**private addendum**), `01 - Flywheel Run Index, Insights and Requests.zip` (HTML run exports), `gemini-workbench.zip` (SQL/Python/txt), `muse-cloud.zip` (2 git `.bundle` backups), `attempt-kimi-fdf-df2-blind-tax-feedback-flywheel.zip` (Kimi experiment run). | **Private local-only. Do NOT upload to public GitHub or public AI Studio projects.** Keep on your computer. Git bundles are cloned locally (`git clone <file>.bundle`) after checking history. The Kimi blind-tax attempt is imported only as historical run evidence tagged `source_assisted_non_blind` unless its manifest proves blind sealing. |
| `main/` + `next` + `three-way-44` layers & `chatgpt.zip` | `discovery-flywheel-main.zip` → **313** clean files (`.pyc` stripped); `review-next-flywheel` delta = all **316** shared files identical + **101** new under `next/`; `three-way-44` delta = **417** identical + **20** new under `next/three-way-44/`; `chatgpt.zip` = **10** clean DDF zips (7 full + 3 one-file stubs for constructions/counterexamples/lemmas — **not** a personal chat export). | Stay on local/Workbench as separate overlay layers (never flatten `main` + `next` by overwriting). Import results via `FlywheelArtifactLink` with `layer` = `main` / `next` / `three-way-44` / `chatgpt-archive`. The 3 stubs carry `STUB_ONLY` badges. |
| Code subrepos in monorepo | `forecast-sim-event` (98 files, **no license**); `assume` (672 files, **MIT**, Python electricity markets); `scikit-agent` (158 files, Python agents, LICENSE); `arbora-city` (5,423 files: TS/pnpm + 664 `.rs` Rust + Python + Lua, LICENSE — token-named files verified benign); `micropolis-js` (180 files, **GPLv3 + Micropolis Public Name License**); `simulopolis` (332 files, C++/CMake, LICENSE). | `assume` & `scikit-agent` run on your local machine in isolated Python `.venv`s as bridge workers. `arbora-city` Rust and `simulopolis` C++ build only locally. `micropolis-js` is clean-room reference only (no copied GPL code into VoidCity). `forecast-sim-event` stays isolated/unredistributed because it has no license. |

### Porting v0.8.2 / W50 Literal Data via `corpus-inbox/`

1. Pick **only** the literal data files you want ported (Act tables, parameter JSON, compass axes, CSV tables — not `ui.js`, `engine.js`, or audit runner scripts) and place them in gitignored **`corpus-inbox/`** in your local clone of the VoidCity project (or ask AI Studio to place uploaded data files into `corpus-inbox/`).
2. Run `npm run import-corpus` (locally or via AI Studio terminal):
   - Uses `@babel/parser` AST **literal-only** extraction — never executes legacy JS (`realpath` containment keeps reads inside `corpus-inbox/`).
   - Zod-validates records, SHA-256 hashes each output into a manifest, and exits `0` cleanly when inbox is empty.
   - Records `source_variant` (`W50_OBSERVATORY` vs `V0_8_2_LOCAL`) and reports conflicting Act IDs across variants instead of silently overwriting.
3. Full inventory, provenance diffs, license fences, and upload boundaries are in `reference/REPO_AND_LICENSE_FENCES.md` §2.5 and `reference/V082_PORT_AND_CORPUS_MANIFEST.md`.

---

## 6. Connecting Your Hub, Local Machine, and API Keys

### Secrets & Keys (never paste secrets into a public chat or commit them)
- **`GEMINI_API_KEY`:** AI Studio normally injects `GEMINI_API_KEY` into its hosted Build runtime automatically. In-app Gemini narrative sifter and Gemini seats read it from server environment (or from the session key vault if you set an override in the UI). The app works fully offline without a Gemini key (deterministic QBN storylets and persona seats).
- **Session Key Vault (built from Piece 1):** open **AI Arena → Provider Keys** or **Audit & Bridge → Session Connection**. Paste `LOCAL_BRIDGE_SECRET`, `DBE_HUB_API_KEY`, OpenAI / xAI Grok / Moonshot Kimi / OpenRouter / Cloudflare API keys, or `FRED_API_KEY`. Keys live **only in server memory** for your session (masked status shown; never logged or saved to disk). On server restart/redeploy you re-enter them — that is intentional security hygiene.
- **`LOCAL_BRIDGE_SECRET` (shared secret for bridge):** set the same strong random string in two places:
  1. AI Studio session vault or secret env (`LOCAL_BRIDGE_SECRET`).
  2. Your local computer's environment variable `LOCAL_BRIDGE_SECRET`.

### Hub defaults (already in spec)
- Hub URL: `https://hybrid-agent-gateway.message-0ad.workers.dev` (`DBE_HUB_URL`).
- Hub ingest path: `DBE_HUB_INGEST_PATH` defaults to `""` (posts directly to `DBE_HUB_URL` as you supplied it). If your Cloudflare Worker expects `/ingest` or another route, change `DBE_HUB_INGEST_PATH` in the in-app **Connection Drawer** and click **Test Hub Ping** — it shows the real HTTP status and response snippet so you can dial it in without editing code.

### Running `local_bridge_agent.py` on your own computer (after Piece 1)
1. Download `local_bridge_agent.py` from **Audit & Bridge → Download local_bridge_agent.py**. It uses **Python standard library only** (no `pip install` needed to run the agent itself). The downloaded file contains **no secrets**.
2. On the same local machine, set env vars and run:

   **Windows PowerShell:**
   ```powershell
   $env:LOCAL_BRIDGE_SECRET = "paste-your-strong-random-secret-here"
   # Optional Hub forwarding / local LLM / heavy worker script:
   $env:DBE_HUB_API_KEY = "paste-your-hub-key-if-used"
   $env:LOCAL_LLM_URL = "http://127.0.0.1:11434/v1"   # Ollama default (optional)
   # Optional: your own local worker script that processes remote_job_request JSON files
   # $env:LOCAL_PYTHON_WORKER_CMD = "python C:\\workers\\voidcity_worker.py"
   python local_bridge_agent.py
   ```

   **macOS / Linux (bash/zsh):**
   ```bash
   export LOCAL_BRIDGE_SECRET="paste-your-strong-random-secret-here"
   export DBE_HUB_API_KEY="paste-your-hub-key-if-used"
   export LOCAL_LLM_URL="http://127.0.0.1:11434/v1"
   # export LOCAL_PYTHON_WORKER_CMD="python3 /path/to/voidcity_worker.py"
   python3 local_bridge_agent.py
   ```
   - The script prints the `APP_URL` it will poll (pre-filled from the public Cloud Run URL of your AI Studio app) and uses HMAC-SHA256 headers (`X-Bridge-Timestamp`, `X-Bridge-Nonce`, `X-Bridge-Signature`) by default (`LOCAL_BRIDGE_AUTH_MODE=static` switches to `X-Bridge-Secret` compatibility header).
   - It polls the app's `/api/bridge/inbox` (Cloud Run public HTTPS is reachable from your laptop — **no port forwarding or router changes needed**), answers `heartbeat_ping` (so you see your machine online in Bridge Console), and processes `remote_job_request` jobs.
   - **Heavy jobs:** if `LOCAL_PYTHON_WORKER_CMD` is unset, the agent honestly replies `worker_not_configured` — and the app falls back or waits per spec rather than inventing results. Point `LOCAL_PYTHON_WORKER_CMD` at your own Python wrapper script to run Diffrax, StatsForecast, ASSUME, electoral-sim, or TreeFARMS locally. Keep separate virtualenvs per repo (`futuresim` needs Python `>=3.12,<3.13`; `electoral-sim` uses Python `3.12–3.13`) — details in `reference/REPO_AND_LICENSE_FENCES.md`.
   - Local custom LLM endpoints from AI Arena's `custom_openai` provider preset: use a Cloudflare Tunnel / Tailscale Funnel HTTPS URL in `LOCAL_TUNNEL_URL` or the provider config; SSRF guard always blocks cloud metadata IPs (`169.254.169.254`, `metadata.google.internal`).

---

## 7. What Is Intentionally Marked `[UNVERIFIED]` / `AUTHORED` (and How to Upgrade It)

We did **not** fabricate constants from images or unverified OCR in your threads/papers. Everything whose exact value could not be verified from primary text is explicitly tagged in `reference/PARAMETERS_QUARTERLY.json` and surfaced in the app with honest badges.

| Item | How it ships in the base build | How you supply the authoritative version |
|---|---|---|
| **M2-micro calibrated `θ̂`** (`r_base`, `gamma_r`, `gamma_drag`, `beta_okun`) | Formula structure exact (`anchoredSoftplus`, `d_ref=100`, `τ_d=15`, FIM κ gate `1e5`); numeric point values `r_base=2.7, γ_r=0.02, γ_drag=0.014, β_okun=-0.4` marked `AUTHORED` / fallback defaults | Run your M2 calibration on Workbench/local worker and push `push_calibration_pack` (with sensitivity matrix `S` for independent FIM check) — or edit sliders in **Method Matrix → Override Profiles** |
| **4-leaf OSDT policy tree table** | Policy-cycle stage uses hysteresis classifier explicitly badged `FALLBACK_HYSTERESIS_CLASSIFIER` | Import verified 4-leaf OSDT JSON in Method Matrix / Workbench tree import (Slice 4 hook) |
| **DeSisto exact graded preference table** | Graded functional form implemented; coefficients tagged `AUTHORED` | Adjust in Method Matrix (`Ledger 3` parameters) or import parameter pack |
| **Paper's exact 12 verbatim falsifiable predictions (2027–2032)** | Register seeded with 12 mechanism-derived drafts labeled `AUTHORED_DRAFT_FROM_RESEARCH` | Click **Research Workbench → Import Paper 12 Predictions JSON** (download template first) |
| **Tensor-25 image-only formula constants** | Image-only constants flagged in `reference/PARAMETERS_QUARTERLY.json` `unverified_flags` (base 16 controls, 25 states, Layer 1 SFC & `OUT` anchor all specified) | Check the 4 `unverified_flags` entries against your source notebook and edit in `PARAMETERS_QUARTERLY.json` or Override Profiles |
| **Empirical TreeFARMS Rashomon tree pack & stability stats** | `treePolicy.ts` DNF/stability engine + Cytoscape viewer live; includes clearly badged `SYNTHETIC DEMO FIXTURE` button | Run `tree_audit_request` on local Workbench → auto-imports via `push_decision_tree` (verifies `p<0.01`, `MCR_->1.15`, Jaccard `≥0.75`, bootstrap `≥40/50`, drift `<10%` IQR) or upload Tree Pack JSON |

### Quick import JSON formats (UI buttons also give downloadable templates)

After Piece 6, **Workbench import buttons** include `[Download Import Template JSON]` that produces strict-schema-valid examples. Expected shapes:

- **Paper 12 Predictions import:** `{ "predictions": [ { "id": "P01", "statement": "...", "quantitative_threshold": "...", "metric_definition": "...", "horizon_window": "2027–2032", "source_provenance_label": "PAPER_VERBATIM" } /* exactly 12 items P01..P12 */ ] }`
- **Tree Pack import (via `push_decision_tree` or upload):** `{ "pack_name": "...", "source": "treefarms-local", "trees": [ /* tree nodes with feature/threshold/op or leaf */ ], "stability_metadata": { "z_p_value": 0.002, "mcr_minus": 1.31, "mcr_plus": 1.18, "jaccard_median": 0.82, "persistence_ratio": 0.86, "persistent_count": 43, "bootstrap_total": 50, "threshold_drift_iqr_ratio": 0.05 } }` (field names validated by Zod schema in app — use template download for exact keys).
- **Calibration Pack:** matches `push_calibration_pack` in System Design §11.2 (`theta`, `diagnostics` incl. `kappa_fim`, `lambda_min_fim`, `cadence_max_diff_pp`, `holdout_crps`, `baseline_crps`, `aci_coverage_80`, `aci_alpha_unclipped`, etc., plus optional `sensitivity_matrix_flat`).

---

## 8. Architecture Diagrams (View Anywhere)

- **In browser (best):** open any `.html` file in `diagrams/` directly in Chrome/Edge/Firefox — fully self-contained offline, dark/light theme toggle, pan/zoom, search, relationship tracing, and native PNG/SVG export. (They are also linked from the delivered interactive gallery.)
- **In the built VoidCity app:** click `[Architecture]` in the top bar — Piece 1 copies `*-light.png` into `public/architecture/` so the modal shows them offline.
- **For print/papers:** use the `*-light.png` files in `diagrams/`.

---

## 9. Non-Negotiable Rules Baked Into the Prompts (Worth Knowing)

1. **`DBE_V0` is read-only** — prompts forbid touching `pjrny/DBE_V0` and forbid committing to `main` on PoliSim repos; all work goes on `voidcity-v1`.
2. **No faked simulation or faked tests** — prompts explicitly forbid claiming tests passed without running them, forbid TS fallbacks masquerading as remote Python/Diffrax runs, forbid fake Gemini `option_id` acceptance, and forbid LLM narrative prose mutating physics.
3. **Security fences** — no remote shell commands over bridge, HMAC or constant-time secret check on bridge, SSRF metadata-IP blocking, strict Zod `.strict()` + prototype-pollution key blocking, CSRF checks, seat tokens stored as SHA-256 hashes and never in URLs, MCP bound on main `0.0.0.0` Express app (not `127.0.0.1`), Firestore default-deny rules for browser clients.
4. **License hygiene** — `micropolis-js` treated as clean-room reference only (GPLv3 + Public Name caution), unlicensed `forecast-sim-event` isolated/not redistributed, private integration bundle excluded, duplicate archives deduplicated. Full details in `reference/REPO_AND_LICENSE_FENCES.md`.
