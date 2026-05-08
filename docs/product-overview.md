# Tax DD AI

Automated Tax Due Diligence pipeline for Italian acquisition targets. Given a document folder and a DD checklist Excel, it extracts structured data from tax filings via Claude API, runs formal verification checks, generates Excel working papers, and produces a draft report.

Built for [Lazzati Rizzi](https://www.lazzatirizzi.it/) — studio legale tributarista.

Per le istruzioni operative in italiano destinate ai professionisti, vedi **[ISTRUZIONI.md](ISTRUZIONI.md)**.

---

## Table of Contents

1. [Setup](#setup)
2. [Web UI (Streamlit)](#web-ui-streamlit)
3. [Quick Start (Full Pipeline)](#quick-start-full-pipeline)
4. [Step-by-Step Usage](#step-by-step-usage)
5. [The Engagement Config](#the-engagement-config)
6. [Configurable Filing Deadlines](#configurable-filing-deadlines)
7. [Extraction Quality & Evaluation](#extraction-quality--evaluation)
8. [Running Individual Scripts](#running-individual-scripts)
9. [Project Structure](#project-structure)
10. [Supported Document Types](#supported-document-types)
11. [Output Files](#output-files)
12. [Testing](#testing)
13. [Cost Considerations](#cost-considerations)

---

## Setup

### Prerequisites

- Python 3.10+
- An [Anthropic API key](https://console.anthropic.com/)

### Installation

```bash
# Clone and enter the project
cd tax-dd-ai

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Set your API key (auto-loaded from .env by all scripts)
echo "ANTHROPIC_API_KEY=sk-ant-..." > .env
```

### Verify installation

```bash
python -m pytest tests/ -v
```

---

## Web UI (Streamlit)

Tax DD AI includes a web interface that wraps the entire CLI pipeline in a lawyer-friendly 5-phase workflow. The CLI and all underlying scripts remain unchanged — the Streamlit app is a UI layer that calls the same Python functions.

### Launch

```bash
source .venv/bin/activate
streamlit run app.py
```

Opens at [http://localhost:8501](http://localhost:8501).

### What it provides

| Phase | What it does | CLI equivalent |
|-------|-------------|---------------|
| **1. Setup** | Create engagement, upload checklist Excel, configure FYs | `run_dd.py init` |
| **2. Ingestion** | Point at data room folder, scan & classify documents | `run_dd.py map` |
| **3. Smart Checklist** | Interactive master-detail table of all checklist items with status badges, year heatmaps, gaps, and linked documents | (manual JSON review) |
| **4. Export** | Per-document streaming extraction with progress bar, analysis pipeline, downloads (Excel, DOCX, ZIP) | `run_dd.py extract/analyze/workpapers/report` |
| **5. Report** | Interactive analysis dashboards: statute deadlines, RF trend, inerenza, CE↔RF cross-reference, 770/F24, IVA | `run_dd.py analyze` |
| **Extraction Quality** | Eval dashboard: compare extractions against ground truth, field-by-field drill-down, score trends | `run_eval.py` |

### Key features

- **Multi-engagement dashboard** — landing page lists all engagements, click to enter any one; delete with two-step confirmation to prevent accidental data loss
- **SQLite persistence** — single `tax_dd.db` file stores engagements, checklist items, documents, extractions, analyses, eval runs, and the `extraction_fields` flat table. Zero config.
- **Flat query layer** — `extraction_fields` table normalises all extracted JSON into queryable rows, enabling SQL-style cross-checks across doc_types and fiscal years
- **Declaration type handling** — integrativa/correttiva/ordinaria priority: analysis always uses the most recent version, deadline checks always use the original
- **Math validation** — after every extraction, a deterministic validator checks arithmetic consistency (e.g., RF55 sum vs variazioni, IRAP ic64 balance, SP totale attivo = passivo, IVA VX1/VX2 exclusivity). Documents with errors are flagged ⚠ and routed to a Review queue
- **Side-by-side review UI** — PDF viewer + editable form for any document flagged as "needs review". Re-validates and repopulates `extraction_fields` on save
- **Extraction evaluation** — compare Claude API extractions against manually verified ground truth, track accuracy over time
- **Bidirectional sync** — if you run the CLI directly, click "Resync" in the UI to catch up with filesystem changes
- **Per-document commits** — extraction saves to DB after each document, so closing the browser mid-run doesn't lose progress
- **Professional aesthetic** — navy/white Notion-like theme with status badges, progress bars, and metric cards

### Architecture

```
app.py                          # Streamlit entry point + routing
├── db/                         # SQLite persistence layer
│   ├── __init__.py             # Connection management (get_db)
│   ├── models.py               # Schema (7 tables incl. extraction_fields, eval_runs)
│   └── repository.py           # CRUD + flatten/populate functions (40+)
├── ui/                         # UI components
│   ├── styles.py               # Custom CSS + 5-phase stepper
│   ├── landing.py              # Multi-engagement dashboard
│   ├── phase1_setup.py         # Phase 1: Engagement setup form
│   ├── phase2_ingest.py        # Phase 2: Document ingestion + scan
│   ├── phase3_checklist.py     # Phase 3: Smart checklist (master-detail)
│   ├── phase4_export.py        # Phase 4: Extraction + analysis + downloads
│   ├── phase5_reports.py       # Phase 5: Report router (sub-page selector)
│   ├── report_periodi_imposta.py  # Report: Statute of limitations
│   ├── report_rf_trend.py      # Report: RF multi-year trend + YoY
│   ├── report_inerenza.py      # Report: Inerenza IRES/IRAP exposure
│   ├── report_cross_ref.py     # Report: CE ↔ RF4/RF5 + IVA vs ricavi
│   ├── report_770_f24.py       # Report: 770 vs F24 payment timeliness
│   ├── report_iva.py           # Report: IVA annual summary
│   ├── eval_dashboard.py       # Extraction quality dashboard
│   └── sync.py                 # Filesystem ↔ DB sync
└── tax_dd.db                   # SQLite database (auto-created)
```

The DB is the query layer. Actual files (PDFs, extracted JSONs, Excel outputs) stay on disk at their existing paths. The DB stores structured metadata and JSON blobs so the UI can query efficiently.

---

## Quick Start (Full Pipeline)

If you already have a checklist Excel and a document folder, run everything in two commands:

```bash
# 1. Initialize from the checklist
python scripts/run_dd.py init "path/to/checklist.xlsx" \
    --root "path/to/engagement/folder" \
    --entity "Target S.r.l." \
    --fiscal-years "2019-2024"

# 2. Run the full pipeline (map + extract + analyze + workpapers + report)
python scripts/run_dd.py all "path/to/engagement/folder/engagement_config.json"
```

This will:
- Scan the document folder and match files to checklist items
- Extract structured data from every PDF via Claude API
- Run all analysis checks (statute, cross-references, inerenza, etc.)
- Generate Excel working papers in `output/`
- Generate a draft .docx report in `output/`

### Dry run first

To see what the pipeline will do without calling the API:

```bash
python scripts/run_dd.py all engagement_config.json --dry-run
```

---

## Step-by-Step Usage

The pipeline has 6 steps. Each can be run independently and re-run safely.

### Step 1: Initialize engagement

Parse the DD checklist Excel and create an `engagement_config.json`:

```bash
python scripts/run_dd.py init "2. Checklist/A. Target - Tax DD Checklist.xlsx" \
    --root "/path/to/engagement" \
    --entity "Target S.r.l." \
    --fiscal-years "2019-2024"
```

**What it does:** Reads the Tax DD and Financial DD sheets from the checklist, extracts sections A-I, maps each item to a document type, auto-detects the entity name and fiscal years.

**Output:** `engagement_config.json` in the engagement root folder.

### Step 2: Map documents

Scan the engagement folder and match documents to the checklist:

```bash
python scripts/run_dd.py map engagement_config.json
```

**What it does:** Classifies every document using a 4-stage pipeline:

| Stage | Method | Confidence | Example |
|-------|--------|-----------|---------|
| 1 | Filename pattern | 0.95 | `rsc23_0018.pdf` -> redditi_sc FY 2022 |
| 2 | Folder hint | 0.6-0.7 | `C1. Redditi/IRAP/` -> irap |
| 3 | Claude API (Haiku) | 0.85 | First-page classification (~$0.01/doc) |
| 4 | Unclassified | 0.0 | Flagged for manual review |

After classification, matches documents to checklist items and identifies gaps.

Use `--no-api` to skip Stage 3 (useful for quick scans without API costs).

**Output:** Updated `engagement_config.json` with document inventory + `output/completeness_report.xlsx`.

### Step 3: Extract data from PDFs

Send PDFs to Claude API for structured extraction:

```bash
# Extract everything
python scripts/run_dd.py extract engagement_config.json

# Extract only a specific document type
python scripts/run_dd.py extract engagement_config.json --type redditi_sc

# Extract only a specific fiscal year
python scripts/run_dd.py extract engagement_config.json --year 2023

# Resume after interruption (skips already-extracted docs)
python scripts/run_dd.py extract engagement_config.json --resume

# Dry run: see what would be extracted
python scripts/run_dd.py extract engagement_config.json --dry-run
```

**What it does:** For each PDF, loads the appropriate extraction prompt from `prompts/`, sends the document to Claude with the prompt, parses the JSON response, saves to `extracted/`.

**Output:** One JSON file per document in `extracted/` (e.g., `redditi_sc_fy2023_filename.json`).

### Step 4: Run analysis

Run all formal and substantive checks:

```bash
# Run all analysis steps
python scripts/run_dd.py analyze engagement_config.json

# Run a specific step only
python scripts/run_dd.py analyze engagement_config.json --step statute
python scripts/run_dd.py analyze engagement_config.json --step cross_ref
python scripts/run_dd.py analyze engagement_config.json --step rf_trend
python scripts/run_dd.py analyze engagement_config.json --step inerenza
python scripts/run_dd.py analyze engagement_config.json --step 770_f24
```

**Analysis steps:**

| Step | What it checks |
|------|---------------|
| `statute` | Filing deadlines + statute of limitations per Art. 43 DPR 600/1973 |
| `cross_ref` | RF4/RF5 vs bilancio CE bridge + IRES vs F24 payments |
| `rf_trend` | Multi-year Quadro RF matrix, flags >20% YoY changes |
| `inerenza` | IRES variazioni vs IRAP deductions per Circ. 36/E/2009 |
| `770_f24` | 770 withholding tax vs F24 payments + ravvedimento |

**Output:** JSON files in `analysis/` (e.g., `statute_calc.json`, `inerenza.json`, `rf_trend.json`).

### Step 5: Generate working papers

Create Excel files matching the firm's Controlli format:

```bash
python scripts/run_dd.py workpapers engagement_config.json
```

**Output** (in `output/`):

| File | Content |
|------|---------|
| `DD Target IRES & IRAP [YEAR].xlsx` | One per FY: d-base, Bilancio, IRES, IRAP, Riepilogo |
| `Check IVA.xlsx` | IVA payment verification + per-FY breakdown |
| `Check versamenti - autonomi, dividendi e dipendenti.xlsx` | Withholding tax: 3 sheets (1040, dividendi, dipendenti) |
| `Check list scadenza accertamento dichiarativi.xlsx` | Filing deadlines and assessment periods |

### Step 6: Generate draft report

Create a Word document with narrative sections:

```bash
# With AI narrative (uses Claude API)
python scripts/run_dd.py report engagement_config.json

# Without AI (data-only fallback, no API calls)
python scripts/report_generator.py --config engagement_config.json --no-ai

# Generate specific section only
python scripts/report_generator.py --config engagement_config.json --section 2.1
```

**Output:** `output/Tax DD Report — Target S.r.l. — DRAFT.docx`

Report structure:
1. Premessa e Perimetro dell'Incarico
2. Controlli Formali (2.1-2.5)
3. Controlli Sostanziali (3.1-3.2)
4. Riepilogo Rischi ed Esposizioni
5. Conclusioni

---

## The Engagement Config

`engagement_config.json` is the central file that controls the entire pipeline. It is created by `init` and updated by every subsequent step. **Every due diligence is different** — the config is designed to be reviewed and edited by the lawyer before running analysis.

### Structure overview

| Field | Type | Set by | Editable? | Purpose |
|-------|------|--------|-----------|---------|
| `entity_name` | string | init | yes | Target entity name |
| `codice_fiscale` | string | init | yes | Tax ID |
| `fiscal_years` | list | init | yes | e.g. `[2019, 2020, 2021, 2022, 2023, 2024]` |
| `dd_scope` | string | init | yes | `"tax"`, `"financial"`, or `"tax_financial"` |
| `root_path` | string | init | no | Absolute path to engagement folder |
| `input_path` | string | init | no | Where source PDFs live |
| `extracted_path` | string | init | no | Where extracted JSONs go |
| `analysis_path` | string | init | no | Where analysis outputs go |
| `output_path` | string | init | no | Where final working papers go |
| `filing_deadlines` | dict | init | **yes** | Filing deadlines per tax type and FY (see below) |
| `documents` | list | map | no | Document inventory (auto-populated) |
| `checklist_sections` | list | init | no | Parsed checklist structure |
| `pipeline_status` | dict | all steps | no | Tracks which steps have been completed |

### What to review before running analysis

After `init` (and optionally after `map`), open `engagement_config.json` and verify:

1. **`entity_name`** and **`codice_fiscale`** — these appear in every working paper and report
2. **`fiscal_years`** — make sure all relevant years are included; add or remove as needed
3. **`filing_deadlines`** — the most important section to review (see next section)
4. **`dd_scope`** — determines which analysis checks run

Save the file and then proceed with `extract` / `analyze` / `workpapers`.

---

## Configurable Filing Deadlines

Italian tax filing deadlines change over time. The deadline for Redditi SC / IRAP / 770 was **November 30** through FY2022, and shifted to **October 31** starting from FY2023. COVID-19 extended FY2019 deadlines even further (e.g. Redditi SC to December 10, 2020). Rather than relying on hardcoded rules that may not cover every edge case, the pipeline generates smart defaults and lets you edit them.

### How it works

1. **`init` generates defaults** — When you run `init`, the pipeline computes the correct filing deadline for every tax type and every fiscal year, based on the Italian tax calendar (including COVID extensions). These are written to `engagement_config.json` under `filing_deadlines`.

2. **You review and edit** — Open the config and verify the deadlines. If a specific engagement has a different deadline (e.g. a client who obtained an extension, or a fiscal year closure that doesn't coincide with the calendar year), change it directly in the JSON.

3. **Analysis uses your config** — When `analyze` runs the statute calculator, it reads `filing_deadlines` from the config. Your overrides take precedence over the hardcoded defaults.

### Example

After running `init` with `--fiscal-years "2019-2024"`, you'll see:

```json
"filing_deadlines": {
  "redditi_sc": {
    "2019": "2020-12-10",
    "2020": "2021-11-30",
    "2021": "2022-11-30",
    "2022": "2023-11-30",
    "2023": "2024-10-31",
    "2024": "2025-10-31"
  },
  "irap": {
    "2019": "2020-12-10",
    "2020": "2021-11-30",
    "2021": "2022-11-30",
    "2022": "2023-11-30",
    "2023": "2024-10-31",
    "2024": "2025-10-31"
  },
  "iva": {
    "2019": "2020-06-30",
    "2020": "2021-04-30",
    "2021": "2022-04-30",
    "2022": "2023-04-30",
    "2023": "2024-04-30",
    "2024": "2025-04-30"
  },
  "770": {
    "2019": "2020-12-10",
    "2020": "2021-11-30",
    "2021": "2022-11-30",
    "2022": "2023-11-30",
    "2023": "2024-10-31",
    "2024": "2025-10-31"
  }
}
```

### Deadline rules reference

| Tax type | FY2019 | FY2020-2022 | FY2023+ |
|----------|--------|-------------|---------|
| Redditi SC | Dec 10 (COVID) | Nov 30 | Oct 31 |
| IRAP | Dec 10 (COVID) | Nov 30 | Oct 31 |
| IVA | Jun 30 (COVID) | Apr 30 | Apr 30 |
| 770 | Dec 10 (COVID) | Nov 30 | Oct 31 |

### Manual override example

If a client filed FY2022 Redditi SC with a legitimate extension to December 15, edit:

```json
"redditi_sc": {
  "2022": "2023-12-15"
}
```

Save and re-run `analyze` — the statute check will use December 15 as the deadline for that year.

### Running the statute calculator standalone with overrides

```bash
python scripts/statute_calculator.py \
  --from-extractions extracted/ \
  --config engagement_config.json \
  -o analysis/statute_calc.json
```

The `--config` flag tells the calculator to read `filing_deadlines` from the engagement config. Without it, hardcoded defaults are used.

---

## Math Validation

Every extraction is automatically validated after saving. The math validator (`scripts/math_validator.py`) runs deterministic arithmetic checks and stores the result on the `documents` table (`math_check_status`, `math_check_score`, `math_check_results`).

| Doc type | Checks performed |
|----------|-----------------|
| `redditi_sc` | RF23 column sums, RF31 detail ↔ total, RF55/RF56 variazioni sums, RF63 cross-check |
| `irap` | ic64 non-null, variazioni_aumento sum ≈ ic50 (€5k threshold), variazioni_diminuzione sum ≈ ic57 |
| `iva` | ve40 non-null, vl30 non-null, VX1/VX2 mutual exclusivity |
| `770` | quadro_st has rows, ritenute_1040_totale non-null |
| `bilancio` | utile_perdita_esercizio non-null, SP balance (attivo = passivo ±1%) |

**Status badges** in Phase 4 document table:

| Badge | Meaning |
|-------|---------|
| `✓ OK` | All checks passed |
| `⚠ Rev.` | One or more checks failed — routed to Review queue |
| `—` | No validator for this doc type |

Documents with `⚠ Rev.` appear in the **Review** panel (sidebar badge shows count). The side-by-side review UI lets a lawyer correct the extraction JSON inline, then re-validates and repopulates `extraction_fields`.

---

## Extraction Quality & Evaluation

The eval framework measures and tracks how accurately Claude extracts data from PDFs. It compares extraction output against manually verified "ground truth" values.

### How it works

1. **Ground truth files** — A lawyer manually verifies key values from the paper form and records them in `evals/ground_truth/{entity}_{doc_type}_fy{year}.json`. Only verified fields need to be included; unverified fields are skipped (not counted as errors).

2. **Eval engine** — Deterministic field-by-field comparison: exact match for numbers (zero tolerance), case-insensitive for strings, key-based matching for arrays (e.g., variazioni matched by `rigo`).

3. **Results** — Per-field pass/fail, overall accuracy score, stored in SQLite `eval_runs` table for trend tracking.

### CLI usage

```bash
# Compare all ground truth files against extractions
python scripts/run_eval.py \
  --ground-truth evals/ground_truth/ \
  --extractions templates/Chemaxia/extracted/

# Single file comparison
python scripts/run_eval.py \
  --ground-truth evals/ground_truth/chemaxia_redditi_sc_fy2022.json \
  --extraction templates/Chemaxia/extracted/redditi_sc_fy2022_test.json

# Save JSON report
python scripts/run_eval.py \
  --ground-truth evals/ground_truth/ \
  --extractions templates/Chemaxia/extracted/ \
  --output evals/results/
```

### Web UI

The **Extraction Quality** dashboard is accessible from the sidebar in the Streamlit app. It shows:

- **Runs table** — all eval runs with scores, matched/mismatched counts, model used
- **Field drill-down** — select a run to see every field comparison (expected vs actual, filterable)
- **Trend chart** — score over time per document type (visible when multiple runs exist)
- **Run from UI** — click "Run Eval" to execute evaluation directly from the browser

### Ground truth format

```json
{
  "_ground_truth_meta": {
    "source_pdf": "path/to/original.pdf",
    "verified_by": "Reviewer name",
    "verified_date": "2026-02-10",
    "coverage": "partial"
  },
  "metadata": { "anno_imposta": 2022 },
  "quadro_rf": {
    "rf4_utile": 554209.0,
    "variazioni_aumento": [
      {"rigo": "RF13", "importo": 5760.0},
      {"rigo": "RF14", "importo": 34800.0}
    ]
  }
}
```

### Data stored in DB

All extractions and eval results are persisted in SQLite:

| Table | What it stores |
|-------|---------------|
| `extractions` | Full JSON blob per extracted document (linked to `documents`) |
| `extraction_fields` | Flat queryable rows rebuilt from active extractions — field_path + numeric/text value per (doc_type, FY). Enables SQL-style cross-checks. |
| `eval_runs` | Per-run scores, field results, model used, timestamp |

The `extraction_fields` table is the query layer: it normalises all extracted JSON into a flat structure so cross-checks like "bilancio ricavi vs IVA volume d'affari" become simple queries. It is rebuilt automatically after each extraction batch.

This enables tracking extraction quality across prompt changes, model upgrades, and new ground truth data.

---

## Running Individual Scripts

Each script can also be run standalone (useful for debugging or partial re-runs):

```bash
# Extract a single PDF
python scripts/pdf_extractor.py "path/to/redditi.pdf" \
    --type redditi_sc \
    -o extracted/redditi_fy2023.json

# Run statute calculator on extracted data
python scripts/statute_calculator.py \
    --from-extractions extracted/ \
    -o analysis/statute_calc.json \
    --format json

# Run inerenza checker
python scripts/inerenza_checker.py \
    --redditi extracted/redditi_sc_fy*.json \
    --irap extracted/irap_fy*.json \
    -o analysis/inerenza.json \
    --excel analysis/inerenza.xlsx

# Run RF trend analysis
python scripts/rf_trend.py \
    --redditi extracted/redditi_sc_fy*.json \
    -o analysis/rf_trend.json \
    --excel analysis/rf_trend.xlsx

# Run 770 vs F24 check
python scripts/cross_ref_770_f24.py \
    --770 extracted/770_fy2023.json \
    --f24 extracted/f24_*.json \
    -o analysis/770_f24_2023.json

# Generate a single working paper
python scripts/generate_ires_irap_wp.py \
    --redditi extracted/redditi_sc_fy2023.json \
    --irap extracted/irap_fy2023.json \
    --bilancio extracted/bilancio_fy2023.json \
    -o "output/DD Target IRES & IRAP 2023.xlsx"
```

---

## Project Structure

```
tax-dd-ai/
├── app.py                         # Streamlit web UI entry point
├── db/                            # SQLite persistence layer
│   ├── __init__.py                # Connection management (get_db)
│   ├── models.py                  # Schema: 7 tables (incl. extraction_fields, eval_runs)
│   └── repository.py              # CRUD + flatten/populate functions (40+)
├── ui/                            # Streamlit UI components
│   ├── styles.py                  # Custom CSS (navy/white theme, 5-phase stepper)
│   ├── landing.py                 # Multi-engagement dashboard
│   ├── phase1_setup.py            # Phase 1: Engagement setup form
│   ├── phase2_ingest.py           # Phase 2: Document ingestion + scan
│   ├── phase3_checklist.py        # Phase 3: Smart checklist (master-detail)
│   ├── phase4_export.py           # Phase 4: Extraction + analysis + downloads
│   ├── phase5_reports.py          # Phase 5: Report router
│   ├── report_periodi_imposta.py  # Report: Statute of limitations table
│   ├── report_rf_trend.py         # Report: RF multi-year trend matrix
│   ├── report_inerenza.py         # Report: IRES/IRAP inerenza exposure
│   ├── report_cross_ref.py        # Report: CE ↔ RF bridge + IVA vs ricavi
│   ├── report_770_f24.py          # Report: 770 vs F24 payment timeliness
│   ├── report_iva.py              # Report: IVA annual summary
│   ├── eval_dashboard.py          # Extraction quality evaluation dashboard
│   └── sync.py                    # Filesystem ↔ DB sync utility
├── scripts/
│   ├── run_dd.py                  # CLI orchestrator
│   ├── pdf_extractor.py           # Claude API extraction + classifiers (schema enforcement, date validation)
│   ├── math_validator.py          # Deterministic arithmetic checks for all 6 doc types
│   ├── eval_engine.py             # Extraction evaluation engine
│   ├── run_eval.py                # Eval CLI runner
│   ├── checklist_parser.py        # DD checklist Excel parser
│   ├── checklist_mapper.py        # Checklist-driven document mapping
│   ├── document_mapper.py         # 4-stage document classification & matching
│   ├── statute_calculator.py      # Filing deadline verification
│   ├── cross_reference.py         # RF4/CE bridge + IRES vs F24
│   ├── cross_ref_770_f24.py       # 770 vs F24 payment matching
│   ├── rf_trend.py                # Multi-year RF trend analysis
│   ├── inerenza_checker.py        # IRES vs IRAP inerenza analysis
│   ├── excel_writer.py            # Excel template engine
│   ├── generate_ires_irap_wp.py   # IRES & IRAP working paper
│   ├── generate_iva_wp.py         # IVA working paper
│   ├── generate_ritenute_wp.py    # Withholding tax working paper
│   ├── generate_statute_wp.py     # Statute check working paper
│   ├── report_generator.py        # Draft .docx report generator
│   ├── models/
│   │   └── engagement.py          # EngagementConfig + filename/folder classifiers
│   └── sources/
│       ├── base.py                # Abstract document source interface
│       └── local.py               # Filesystem document source
├── prompts/                       # Claude API extraction prompts
│   ├── extract_redditi_sc.md      # Modello Redditi SC (with multi-box RF support)
│   ├── extract_irap.md            # IRAP declaration extraction
│   ├── extract_iva.md             # IVA declaration extraction
│   ├── extract_770.md             # Modello 770 (with priority field guidance)
│   ├── extract_f24.md             # F24 payment extraction
│   ├── extract_bilancio.md        # Bilancio d'esercizio extraction
│   └── report_template.md         # Report narrative prompt
├── evals/                         # Extraction evaluation framework
│   ├── ground_truth/              # Manually verified extraction values
│   ├── results/                   # Auto-generated eval reports
│   └── README.md                  # Format documentation
├── tests/
│   ├── test_chemaxia.py           # End-to-end Chemaxia validation (49 tests)
│   ├── test_synthetic.py          # Synthetic ACME engagement test (15 tests)
│   ├── test_eval.py               # Eval engine tests (27 tests)
│   └── fixtures/                  # Test data
├── templates/                     # Reference data (Chemaxia engagement)
├── output/                        # Generated files
├── requirements.txt
└── README.md
```

### Engagement folder structure (created by `init`)

```
engagement_root/
├── engagement_config.json         # Pipeline state & config
├── input/                         # Source documents (PDFs)
│   ├── A1. Bilanci/
│   ├── C1. Redditi SC/
│   ├── D1. IVA/
│   ├── F1. 770/
│   └── F3. F24/
├── extracted/                     # JSON extractions from Claude API
├── analysis/                      # Analysis outputs (JSON + Excel)
└── output/                        # Final working papers & report
```

---

## Supported Document Types

| Type | Italian Name | Prompt | Model |
|------|-------------|--------|-------|
| `redditi_sc` | Modello Redditi SC | `extract_redditi_sc.md` | Sonnet |
| `irap` | Dichiarazione IRAP | `extract_irap.md` | Sonnet |
| `iva` | Dichiarazione IVA | `extract_iva.md` | Sonnet |
| `770` | Modello 770 | `extract_770.md` | Sonnet |
| `f24` | Modello F24 | `extract_f24.md` | Haiku (cheaper) |
| `bilancio` | Bilancio d'Esercizio | `extract_bilancio.md` | Sonnet |

---

## Output Files

### Working Papers (Excel)

| File | Sheets |
|------|--------|
| DD [Entity] IRES & IRAP [YEAR].xlsx | d-base, Bilancio, IRES, IRAP, Riepilogo Imposte |
| Check IVA.xlsx | Versamenti IVA, IVA [YEAR] per FY |
| Check versamenti - autonomi, dividendi e dipendenti.xlsx | Autonomi (1040), Dividendi, Dipendenti |
| Check list scadenza accertamento dichiarativi.xlsx | Riepilogo (all tax types, all FYs) |

### Report (Word)

| File | Sections |
|------|----------|
| Tax DD Report — [Entity] — DRAFT.docx | Premessa, Controlli Formali (2.1-2.5), Controlli Sostanziali (3.1-3.2), Riepilogo Rischi, Conclusioni |

---

## Testing

91 tests across 3 test files:

```bash
# Run all tests
python -m pytest tests/ -v

# Run only Chemaxia tests (requires template data)
python -m pytest tests/test_chemaxia.py -v    # 49 tests

# Run only synthetic tests (no external data needed)
python -m pytest tests/test_synthetic.py -v   # 15 tests

# Run only eval engine tests
python -m pytest tests/test_eval.py -v        # 27 tests
```

---

## Cost Considerations

Claude API costs per engagement (estimated for ~50 PDFs):

| Document type | Count (typical) | Model | Est. cost |
|--------------|----------------|-------|-----------|
| Classification (Stage 3) | ~50 ambiguous | Haiku | ~$0.50 |
| Redditi SC | 6 | Sonnet | ~$3 |
| IRAP | 6 | Sonnet | ~$3 |
| IVA | 6 | Sonnet | ~$3 |
| 770 | 6 | Sonnet | ~$3 |
| Bilancio | 6 | Sonnet | ~$3 |
| F24 | 50+ | Haiku | ~$1 |
| Report (10 sections) | 10 calls | Sonnet | ~$2 |
| **Total** | | | **~$18.50** |

Use `--dry-run` to preview what will be extracted before committing API credits. Use `--no-ai` on the report and `--no-api` on the mapper to skip API calls entirely.

---

## Typical Workflow Example

```bash
# Setup
source .venv/bin/activate
# API key is auto-loaded from .env — no export needed

# Step 1: Initialize from checklist
python scripts/run_dd.py init \
    "templates/Chemaxia/2. Checklist/A. Chemaxia - Tax  FInancial DD Checklist DRAFT.xlsx" \
    --root "templates/Chemaxia" \
    --entity "Chemaxia S.r.l." \
    --fiscal-years "2019-2024"

# Step 2: Map documents
python scripts/run_dd.py map "templates/Chemaxia/engagement_config.json"

# Step 3: Preview extraction plan
python scripts/run_dd.py extract "templates/Chemaxia/engagement_config.json" --dry-run

# Step 3b: Extract (start with one type to verify)
python scripts/run_dd.py extract "templates/Chemaxia/engagement_config.json" \
    --type redditi_sc --year 2023

# Step 3c: Extract everything else
python scripts/run_dd.py extract "templates/Chemaxia/engagement_config.json" --resume

# Step 4: Run analysis
python scripts/run_dd.py analyze "templates/Chemaxia/engagement_config.json"

# Step 5: Generate working papers
python scripts/run_dd.py workpapers "templates/Chemaxia/engagement_config.json"

# Step 6: Generate report (without AI for a quick preview)
python scripts/report_generator.py \
    --config "templates/Chemaxia/engagement_config.json" \
    --no-ai

# Step 6b: Generate report with AI narrative
python scripts/run_dd.py report "templates/Chemaxia/engagement_config.json"
```
