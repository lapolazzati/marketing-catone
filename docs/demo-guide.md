# Tax DD AI — Demo Guide

Complete step-by-step demo script. All commands run from the project root: `tax-dd-ai/`

**Preparation checklist** (before the demo):
- [ ] Virtual environment activated: `source .venv/bin/activate`
- [ ] `.env` file with `ANTHROPIC_API_KEY` set
- [ ] Chemaxia template data present in `templates/Chemaxia/`
- [ ] No stale `tax_dd.db` from prior runs (delete it for a clean demo, or keep it to show multi-engagement)
- [ ] Tests passing: `python -m pytest tests/ -v` (91 tests)

---

## Part 1: Web UI Demo (Recommended — show this first)

### Launch

```bash
source .venv/bin/activate
streamlit run app.py
```

Opens at [http://localhost:8501](http://localhost:8501).

### Walkthrough

**Step 1 — Landing page** (30 sec)
- Shows all engagements (empty if fresh DB)
- Delete button requires two-step confirmation — no accidental data loss
- Click **New Engagement** to start

**Step 2 — Phase 1: Setup** (1 min)
- Entity Name: `Chemaxia S.R.L.`
- Fiscal Year Start: `2019`, End: `2024`
- DD Scope: `Tax & Financial`
- Upload the checklist Excel: `templates/Chemaxia/2. Checklist/A. Chemaxia - Tax  FInancial DD Checklist DRAFT.xlsx`
- Click **Create Engagement**
- **Talking point**: "The system parses the Excel checklist and creates a structured engagement with all sections and items."

**Step 3 — Phase 2: Ingestion** (2 min)
- Data Room Folder Path: enter the full path to `templates/Chemaxia`
  - The path persists across page reruns (fixed session state)
- Toggle AI Classification off for a fast demo (or on for Haiku-based classification)
- Click **Scan Documents**
- **Show**: the 4 metric cards (Total / Found / Partial / Missing)
- **Talking point**: "Documents are classified using a 4-stage pipeline: filename pattern, folder hint, AI classification (Haiku), and manual review for unknowns."
- Click **Continue to Checklist**

**Step 4 — Phase 3: Smart Checklist** (2 min)
- Filter by status: click **Missing** to show gaps
- Use the section dropdown to navigate to specific DD areas (e.g., "C. Imposte dirette")
- A blue banner below the table guides selection — choose an item from the dropdown to open the detail panel
- Detail panel shows: year coverage heatmap (🟢 = found, 🔴 = missing), gaps list, linked documents
- Close detail panel with the "✕ Chiudi dettaglio" button
- **Talking point**: "This is the lawyer's central view. Every checklist item shows which years are covered and where the gaps are."
- Click **Continue to Export**

**Step 5 — Phase 4: Export** (3-5 min depending on API)
- Per-doc checkboxes: each document has a native checkbox + full filename, FY, status, math badge, confidence, matched-by columns
- Use **Seleziona tutti** / **Deseleziona tutti** for bulk selection; individual checkboxes persist across reruns
- **Math column**: shows `✓ OK` / `⚠ Rev.` / `—` — hover to see which checks ran
- Click **Estrai (N)** — per-document progress bar, saves to DB after each document, runs math validation automatically
- If the sidebar shows "🔍 Review (N)", click it to see documents with math errors; review side-by-side with the PDF
- Click **Run Analysis** — runs all 5 checks (statute, cross-reference, trend, inerenza, 770/F24)
- Click **Generate Working Papers** — produces Excel files
- Download individual files or click **Download All as ZIP**
- **Talking point**: "Every extraction is validated automatically against the form's own arithmetic. Errors are flagged immediately so the lawyer can review before the analysis runs."

**Step 6 — Extraction Quality** (2 min)
- Click the **Extraction Quality** button in the sidebar (bar chart icon)
- Click **Run Eval** to evaluate extractions against ground truth
- **Show**: the runs table with score (e.g., 100.0% for Chemaxia Redditi SC FY2022)
- Click on a run to drill down: field-by-field comparison (expected vs actual)
- Filter by match status (Match / Mismatch / Missing)
- **Talking point**: "We have manually verified ground truth for key fields. The eval engine compares every extracted value against the verified ones. This lets us track extraction quality across prompt changes and model upgrades."

### Multi-engagement

Go back to the dashboard (sidebar button) and create additional engagements. Each has its own 4-phase workflow.

### CLI sync

If you run CLI
 commands while the UI is open, click **Resync** (Phase 2 or Phase 3) to update the DB with filesystem changes.

---

## Part 2: CLI Demo

All CLI commands below are an alternative to the Web UI. The underlying pipeline is identical.

---

## A. Chemaxia Demo (copy-paste ready)

### 1. Init — Parse the checklist

```bash
.venv/bin/python scripts/run_dd.py init "templates/Chemaxia/2. Checklist/A. Chemaxia - Tax  FInancial DD Checklist DRAFT.xlsx" --entity "Chemaxia S.R.L" --fiscal-years 2019-2024
```

### 2. Map — Checklist-driven document mapping

```bash
.venv/bin/python scripts/run_dd.py map templates/Chemaxia/engagement_config.json --no-api
```

Outputs:
- `templates/Chemaxia/output/checklist_mapping.json` — structured mapping per checklist item
- `templates/Chemaxia/matched/` — renamed copies of high-confidence documents (client-facing view)

To include Haiku classification for uncertain PDFs (slower, needs ANTHROPIC_API_KEY):
```bash
.venv/bin/python scripts/run_dd.py map templates/Chemaxia/engagement_config.json
```

To lower the copy threshold (default 0.95):
```bash
.venv/bin/python scripts/run_dd.py map templates/Chemaxia/engagement_config.json --no-api --copy-threshold 0.80
```

### 3. Extract — Pull structured data from PDFs (requires ANTHROPIC_API_KEY)

```bash
# Dry run first (no API calls, just shows what it would extract)
.venv/bin/python scripts/run_dd.py extract templates/Chemaxia/engagement_config.json --dry-run

# Real extraction
.venv/bin/python scripts/run_dd.py extract templates/Chemaxia/engagement_config.json
```

### 4. Analyze — Cross-references, statute of limitations, trends

```bash
.venv/bin/python scripts/run_dd.py analyze templates/Chemaxia/engagement_config.json
```

### 5. Working Papers — Generate Excel outputs

```bash
.venv/bin/python scripts/run_dd.py workpapers templates/Chemaxia/engagement_config.json
```

### 6. Report — Generate draft .docx

```bash
.venv/bin/python scripts/run_dd.py report templates/Chemaxia/engagement_config.json
```

### 7. Eval — Measure extraction quality

```bash
# Compare all ground truth files against extractions
.venv/bin/python scripts/run_eval.py \
  --ground-truth evals/ground_truth/ \
  --extractions templates/Chemaxia/extracted/

# Single file comparison
.venv/bin/python scripts/run_eval.py \
  --ground-truth evals/ground_truth/chemaxia_redditi_sc_fy2022.json \
  --extraction templates/Chemaxia/extracted/redditi_sc_fy2022_test.json

# Save JSON report
.venv/bin/python scripts/run_eval.py \
  --ground-truth evals/ground_truth/ \
  --extractions templates/Chemaxia/extracted/ \
  --output evals/results/
```

### One-shot (steps 2-6 all at once)

```bash
.venv/bin/python scripts/run_dd.py all templates/Chemaxia/engagement_config.json
```

---

## B. Generic — New Data Room

Replace the placeholders:
- `<ENTITY>` — company name (e.g. "Acme S.p.A")
- `<FOLDER>` — folder name under `templates/` (e.g. "Acme")
- `<YEARS>` — fiscal year range (e.g. "2020-2024")
- `<CHECKLIST>` — path to the checklist Excel file inside the data room

### 0. Folder structure

Place the data room under `templates/<FOLDER>/`. Expected layout:

```
templates/<FOLDER>/
  1. LOI/
  2. Checklist/          <-- checklist Excel goes here
  3. DD Tax/             <-- tax declarations (Redditi, IRAP, IVA, 770, F24)
    A. Informazioni generali/
      A1. Bilanci.../
      A2. Bilanci verifica.../
    C. Imposte dirette/
      C1. Redditi.../
    D. IVA/
      D1. Dichiarazioni IVA.../
    F. Sostituto imposta/
      F1. Modello 770.../
      F3. F24 quietanze.../
  4. DD Finance/         <-- financial docs (bilanci, crediti, debiti, etc.)
    A. Conto Economico/
    B. Stato Patrimoniale/
  5. Controlli/          <-- any additional control docs
```

### 1. Init

```bash
.venv/bin/python scripts/run_dd.py init "templates/<FOLDER>/<CHECKLIST>" --entity "<ENTITY>" --fiscal-years <YEARS>
```

Example:
```bash
.venv/bin/python scripts/run_dd.py init "templates/Acme/2. Checklist/Acme - DD Checklist.xlsx" --entity "Acme S.p.A" --fiscal-years 2020-2024
```

### 2. Map

```bash
.venv/bin/python scripts/run_dd.py map templates/<FOLDER>/engagement_config.json --no-api
```

### 3. Extract (dry run first)

```bash
.venv/bin/python scripts/run_dd.py extract templates/<FOLDER>/engagement_config.json --dry-run
.venv/bin/python scripts/run_dd.py extract templates/<FOLDER>/engagement_config.json
```

### 4. Analyze

```bash
.venv/bin/python scripts/run_dd.py analyze templates/<FOLDER>/engagement_config.json
```

### 5. Working Papers

```bash
.venv/bin/python scripts/run_dd.py workpapers templates/<FOLDER>/engagement_config.json
```

### 6. Report

```bash
.venv/bin/python scripts/run_dd.py report templates/<FOLDER>/engagement_config.json
```

### Or all at once (steps 2-6)

```bash
.venv/bin/python scripts/run_dd.py all templates/<FOLDER>/engagement_config.json
```

---

## Output Structure

After running `map`, you get two views:

### Internal view (original data room)
Files stay in their original locations under `3. DD Tax/`, `4. DD Finance/`, etc.

### Client view (`matched/` folder)
High-confidence documents are copied with clean names:
```
matched/
  A/
    A.1 - Bilancio [2019].pdf
    A.1 - Bilancio [2020].pdf
  C/
    C.1 - Redditi SC [2022].pdf
    C.1 - Redditi SC [2023].pdf
  F/
    F.3 - F24 [2023].pdf
```

### JSON mapping (`output/checklist_mapping.json`)
Structured per-item results with status, documents found, gaps, and year coverage.

---

## Part 3: Testing (show reliability)

```bash
# Run all 91 tests
python -m pytest tests/ -v

# Breakdown:
# test_chemaxia.py  — 49 tests (end-to-end Chemaxia validation)
# test_synthetic.py — 15 tests (synthetic ACME engagement)
# test_eval.py      — 27 tests (eval engine: matching, arrays, scoring)
```

**Talking point**: "We have 91 deterministic tests covering cross-checks, math consistency, and the eval framework. No ML in the testing — everything is formal verification."

---

## Quick Reference

| What | Command |
|------|---------|
| Launch web UI | `streamlit run app.py` |
| Run all tests | `python -m pytest tests/ -v` |
| Init engagement | `python scripts/run_dd.py init <checklist.xlsx> --entity <name> --fiscal-years <range>` |
| Map documents | `python scripts/run_dd.py map <config.json>` |
| Extract PDFs | `python scripts/run_dd.py extract <config.json>` |
| Run analysis | `python scripts/run_dd.py analyze <config.json>` |
| Working papers | `python scripts/run_dd.py workpapers <config.json>` |
| Draft report | `python scripts/run_dd.py report <config.json>` |
| All at once | `python scripts/run_dd.py all <config.json>` |
| Eval extractions | `python scripts/run_eval.py --ground-truth evals/ground_truth/ --extractions <extracted/>` |

---

## Tips

- Always run from the project root (`tax-dd-ai/`)
- Paths start with `templates/`, never with `tax-dd-ai/`
- `--no-api` skips Haiku classification (fast, uses filename/folder matching only)
- `--copy-threshold 0.80` lowers the bar for copying to matched/ (default 0.95)
- Use `--dry-run` on extract to preview before burning API credits
- Use `--resume` on extract to skip already-processed PDFs
- Outputs land in `templates/<FOLDER>/output/`
- If data room uses different folder names (e.g., "DD Fiscale" instead of "3. DD Tax"), update the `folder_mapping` in `engagement_config.json`
- Delete `tax_dd.db` for a clean demo (it will be recreated automatically)
