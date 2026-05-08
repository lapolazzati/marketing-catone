# Tax DD AI — Product Requirements Document

## Context

We're building an automation pipeline for Italian tax due diligence engagements. The client is a law firm (Lazzati Rizzi) that performs DD on acquisition targets. Their workflow is document-heavy and mechanical — we automate the mechanical parts and hand structured results to the lawyers for judgment.

First engagement: Chemaxia S.r.l. (chemical company). €15K, 45-day deadline, ~6 fiscal years of documents.

## Architecture

```
SharePoint DataRoom (client shares link)
    │
    ▼
Local folder structure (organized per checklist)
    │
    ▼  pdf_extractor.py × each document type
Structured JSON extractions
    │
    ├──▶ statute_calculator.py     → formal verification tables
    ├──▶ cross_reference.py        → RF4↔CE, declared↔paid
    ├──▶ rf_trend.py               → multi-year Quadro RF analysis
    ├──▶ inerenza_checker.py       → IRES↔IRAP deductibility check
    └──▶ dd_query.py               → natural language query layer
          │
          ▼
    report_generator.py → draft .docx
```

**Tech stack:** Python 3.12+, anthropic SDK, python-docx, openpyxl. No frameworks. Claude API for extraction and report writing. they get the reports, staying in excel, also every output from json we need to create an excel file with that logic. They are tax lawyers they are used to work in excel.

**Key principle:** n8n is orchestration only. All logic lives in Python scripts that can be tested independently with file paths as input. No database, everything is stored in the file system. The dashboard is built with Streamlit.

## Folder structure

```
tax-dd-ai/
├── scripts/
│   ├── pdf_extractor.py          ✅ DONE
│   ├── statute_calculator.py     ✅ DONE
│   ├── cross_reference.py        ✅ DONE
│   ├── dd_query.py               ✅ DONE
│   ├── rf_trend.py               🔨 TO BUILD
│   ├── cross_ref_770_f24.py      🔨 TO BUILD
│   ├── inerenza_checker.py       🔨 TO BUILD
│   ├── report_generator.py       🔨 TO BUILD
│   └── run_extraction.sh         🔨 TO BUILD
├── prompts/
│   ├── extract_redditi_sc.md     ✅ DONE
│   ├── extract_bilancio.md       ✅ DONE
│   ├── extract_irap.md           🔨 TO BUILD
│   ├── extract_770.md            🔨 TO BUILD
│   ├── extract_f24.md            🔨 TO BUILD
│   ├── extract_iva.md            🔨 TO BUILD
│   └── generate_report.md        🔨 TO BUILD
├── templates/
│   └── report_template.docx      🔨 TO BUILD
├── output/
├── logs/
└── .env                          (ANTHROPIC_API_KEY)
```

## Engagement folder structure (per client)

```
engagement_chemaxia/
├── input/
│   ├── A1_bilanci/                ← Bilanci e nota integrativa (1 PDF per year)
│   ├── C1_ires/                   ← Dichiarazioni Redditi SC (1 PDF per year)
│   ├── C2_irap/                   ← Dichiarazioni IRAP (1 PDF per year)
│   ├── D_iva/                     ← Dichiarazioni IVA (1 PDF per year)
│   ├── F1_770_autonomi/           ← Modello 770 autonomi (1 PDF per year)
│   ├── F1_770_dipendenti/         ← Modello 770 dipendenti (1 PDF per year)
│   ├── F3_f24/                    ← F24 payment receipts (multiple per year)
│   └── checklist.xlsx
├── extracted/                     ← JSON outputs
├── analysis/                      ← Cross-reference results
└── output/                        ← Final deliverables
```

---

## What the lawyers actually do (verbatim instructions)

These are the 5 steps from the law firm. Each maps to one or more scripts.

### Lawyer Step 1: Map documents from DataRoom

> "Mappare i documenti sulla Dataroom, importandoli sulle nostre cartelle secondo lo schema di checklist."

Operator downloads from SharePoint and sorts into the folder structure above. We need to create either an n8n workflow or a python script that checks the @checklist fiscale and updates an excel file with the status of the documents. This excel file is used to track the progress of the engagement. So we don't need a frontend, we work where they workl

### Lawyer Step 2: RF4/RF5 ↔ Bilancio CE verification

> "Verifica corrispondenza tra rigo RF4 (o RF5 per perdita) del Modello IRES e utile (perdita) dell'esercizio nel CE del bilancio del corrispettivo anno"

**Scripts:** `pdf_extractor.py -t redditi_sc`, `pdf_extractor.py -t bilancio`, `cross_reference.py`

### Lawyer Step 3: Filing deadline verification

> "Verifica che le dichiarazioni siano state trasmesse entro i termini di legge. Per verificare data di presentazione dei dichiarativi → fermandoti alla pag. 3 (ricevuta), dove c'è scritto Protocollo N."

**Scripts:** `pdf_extractor.py` (metadata extraction), `statute_calculator.py`

### Lawyer Step 4: Quadro RF multi-year trend

> "Mettere in colonna e confrontare anno per anno le righe compilate del quadro RF del Modello IRES, così da vedere trend storico dei valori. Ci interessano le singole colonne e non solo l'aggregato del rigo."
>
> "Sui righi da RF118 a RF120, proverei a fare uno sforzo di confronto tra valore finale di periodo e valore iniziale di periodo successivo (cross-check tra dichiarazioni di FY diversi)"

**Scripts:** `rf_trend.py`

### Lawyer Step 5: 770 cod. 1040 → F24 payment verification

> "Verificare, per i modelli 770, che gli importi con codice 1040, siano stati versati nei giorni indicati. Verificare corrispondenza tra data del rigo e modello F24."

**Scripts:** `pdf_extractor.py -t 770`, `pdf_extractor.py -t f24`, `cross_ref_770_f24.py`

---

## Components to build (in priority order)

### 1. `prompts/extract_irap.md`

**Purpose:** Extract structured data from Dichiarazione IRAP.

**Why it matters:** The IRAP base imponibile is needed for the inerenza check (the star finding of the Chemaxia report). IRAP starts from CE differenza A-B and applies its own adjustments — if a cost was added back for IRES (variazione in aumento in RF) but left deducted for IRAP, that's a risk.

**Key fields to extract:**

```
metadata:
  - modello (e.g., "IRAP 2024")
  - anno_imposta
  - data_presentazione
  - codice_fiscale
  - dichiarazione_integrativa (true/false)

sezione_I (determinazione del valore della produzione):
  - ic1_ricavi (corrispondente a CE voce A1)
  - ic5_altri_ricavi
  - ic1_totale_componenti_positivi
  - ic6_materie_prime (corrispondente a CE B6)
  - ic7_servizi (corrispondente a CE B7)
  - ic8_godimento_beni (corrispondente a CE B8)
  - ic13_ammortamenti (corrispondente a CE B10)
  - ic17_totale_componenti_negativi
  - ic19_differenza (= valore produzione netta, starting point)
  
  # CRITICAL FOR INERENZA:
  - ic_variazioni_aumento: [{rigo, descrizione, importo}]
  - ic_variazioni_diminuzione: [{rigo, descrizione, importo}]
  - ic_valore_produzione_netta (after adjustments)

sezione_II_III (deduzioni):
  - deduzioni_personale (cuneo fiscale)
  - deduzione_forfettaria
  - totale_deduzioni
  
base_imponibile:
  - irap_base_imponibile
  - aliquota (typically 3.9% or regional variation)
  - irap_lorda
  - irap_netta
  - irap_a_debito
  - irap_a_credito
  - acconti_versati

dd_cross_reference_inputs:
  - componenti_negativi_for_inerenza: {totale, detail[]}
    # These are the IRAP-deducted costs to compare against IRES variazioni
```

**Acceptance criteria:**
- Prompt file at `prompts/extract_irap.md`
- Add `"irap": "extract_irap.md"` to DOC_TYPE_MAP in pdf_extractor.py (already there, just needs the prompt file)
- System prompt + user prompt structure matching existing prompts
- JSON output schema with all fields above
- Extraction rules for Italian number formatting
- Cross-reference section for downstream inerenza check

**Validation:** Run against Chemaxia IRAP declarations if available in data room. Compare extracted base imponibile against values in Chemaxia report.

---

### 2. `scripts/inerenza_checker.py`

**Purpose:** Compare IRES variazioni in aumento against IRAP deductions to find costs that are non-deductible for IRES but were deducted for IRAP.

**Why it matters:** This is the main finding in the Chemaxia report (€8.5K→€23.7K over 5 years). Per Circolare 36/E/2009, costs that lack "inerenza" (relevance to the production of income) should not be deducted for IRAP either.

**Input:**
- Redditi SC extracted JSONs (all fiscal years)
- IRAP extracted JSONs (all fiscal years)

**Logic:**
```
For each fiscal year:
  1. Get IRES variazioni in aumento (from quadro_rf.variazioni_aumento)
     These are costs deducted in CE but NOT deductible for IRES
  
  2. Get IRAP componenti negativi (from sezione_I)
     These are costs deducted for IRAP
  
  3. For each IRES variazione in aumento:
     - Check if the same cost category appears to be deducted in IRAP
     - Flag items where the cost is non-deductible for IRES but deducted for IRAP
     
  4. Calculate total inerenza exposure per year
  5. Show multi-year trend
```

**Matching logic:** The tricky part — IRES righi (RF7, RF12, RF22, RF31) don't map 1:1 to IRAP righi. The matching is by category:
- RF7 (compensi amministratori) → should not be in IRAP componenti negativi
- RF12 (ammortamenti non deducibili) → compare against IRAP IC13
- RF22 (spese autoveicoli) → partial deductibility, compare limits
- RF31 (altre variazioni) → requires Claude judgment to categorize

**Output:**
```json
{
  "fiscal_year": 2023,
  "ires_variazioni_aumento_totale": 23700,
  "potential_inerenza_items": [
    {
      "category": "Spese autoveicoli",
      "ires_rigo": "RF22",
      "ires_amount": 4100,
      "irap_status": "appears deducted",
      "irap_reference": "IC7 (servizi) or IC17",
      "risk": "medium",
      "note": "Cost exceeds IRES deductibility limit but full amount in IRAP"
    }
  ],
  "total_inerenza_exposure": 23700,
  "trend": [
    {"fy": 2019, "exposure": 8500},
    {"fy": 2020, "exposure": 11900},
    ...
  ]
}
```

**CLI:**
```bash
python inerenza_checker.py \
  -r extracted/ires_fy2019.json extracted/ires_fy2020.json ... \
  -i extracted/irap_fy2019.json extracted/irap_fy2020.json ... \
  -o analysis/inerenza.json \
  --verbose
```

**Acceptance criteria:**
- Finds the same inerenza amounts as the Chemaxia report for each fiscal year
- Shows multi-year trend
- Categorizes items by risk level (high/medium/low)
- Explains each finding in Italian (for the report)
- Handles years where IRAP data is missing gracefully

---

### 3. `scripts/rf_trend.py`

**Purpose:** Put all Quadro RF righi in columns across fiscal years to see historical trends.

**Input:** Multiple Redditi SC extracted JSONs.

**Output:**
1. JSON with multi-year comparison
2. Excel file (.xlsx) with the same data formatted for lawyers

**Logic:**
```
For each fiscal year's Redditi SC extraction:
  1. Collect all RF righi that have non-null values
  2. For righi with multiple columns, preserve each column separately
  
Build matrix: rows = righi, columns = fiscal years
Flag:
  - Righi where values change significantly (>20% year-over-year)
  - Righi where values appear/disappear
  - RF118-RF120: compare FY(n) closing vs FY(n+1) opening
```

**Special handling for RF118-RF120:**
These are fiscal value reconciliation righi. RF118 col.X at end of FY2022 should match RF118 col.Y at start of FY2023. Any discrepancy means the fiscal values drifted between declarations.

**CLI:**
```bash
python rf_trend.py \
  -r extracted/ires_fy2019.json extracted/ires_fy2020.json ... \
  -o analysis/rf_trend.json \
  --xlsx analysis/rf_trend.xlsx \
  --verbose
```

**Excel output format:**
- Sheet 1: Full RF comparison (all righi × all years)
- Sheet 2: Changes only (righi with significant movement)
- Sheet 3: RF118-120 cross-year check
- Conditional formatting: red for large deltas, green for matching values

**Acceptance criteria:**
- Handles 2-6 fiscal years
- Preserves column-level granularity (not just rigo totals)
- RF118-120 cross-year check with explicit delta reporting
- Excel output readable by lawyers (Italian headers, proper number formatting)
- Trend flags (rising, falling, stable, new, disappeared)

---

### 4. `prompts/extract_770.md`

**Purpose:** Extract data from Modello 770 (sostituto d'imposta) declarations.

**Key fields:**
```
metadata:
  - modello, anno_imposta, data_presentazione, codice_fiscale
  - tipo: "ordinario" | "semplificato"

quadro_st (ritenute operate):
  - For each row:
    - codice_tributo (we care about 1040 for autonomi)
    - periodo_riferimento (month/year)
    - importo_ritenuta
    - data_versamento
    - importo_versato
    - note_versamento (codice per ravvedimento, etc.)

quadro_sx (riepilogo compensazioni):
  - crediti, eccedenze, compensazioni

# Pre-filtered for DD:
dd_ritenute_1040: [
  {
    codice_tributo: "1040",
    periodo: "01/2023",
    ritenuta: 1500.00,
    data_versamento: "16/02/2023",
    importo_versato: 1500.00
  }
]
```

**Acceptance criteria:**
- Extracts all Quadro ST rows
- Pre-filters codice tributo 1040 into convenience field
- Handles both 770 Ordinario and Semplificato
- Date formatting consistent (DD/MM/YYYY)

---

### 5. `prompts/extract_f24.md`

**Purpose:** Extract payment data from F24 receipts (quietanze di pagamento).

F24 forms have multiple sections (Erario, Regioni, INPS, etc.). We care primarily about:
- Sezione Erario for IRES/IRAP/IVA/ritenute payments
- Codice tributo to identify what was paid
- Data versamento
- Importi a debito / a credito

**Key fields:**
```
metadata:
  - data_versamento (payment date)
  - contribuente (taxpayer name + codice fiscale)
  - intermediario (if paid via intermediary)

sezione_erario: [
  {
    codice_tributo: "1040",
    rateazione: null,
    periodo_riferimento: "012023",
    importo_debito: 1500.00,
    importo_credito: null
  }
]

sezione_regioni: [
  {
    codice_tributo: "3800",  # IRAP acconto
    ...
  }
]

totale_debito: 5000.00
totale_credito: 0.00
saldo: 5000.00
```

**Note:** F24 receipts often come as single-page PDFs, one per payment. There can be dozens per fiscal year. The extraction needs to be fast and cheap — consider whether Haiku is sufficient for these simpler documents.

**Acceptance criteria:**
- Extracts all sezione erario rows
- Handles multi-section F24s
- Works with both PDF and image-based scans (some F24 receipts are scanned)
- Handles "F24 cumulativo" (multiple payments in one form)

---

### 6. `scripts/cross_ref_770_f24.py`

**Purpose:** Verify that withholding taxes declared in 770 were actually paid via F24.

**Input:**
- 770 extracted JSONs (with dd_ritenute_1040 pre-filtered)
- F24 extracted JSONs (with sezione_erario)

**Logic:**
```
For each 770 row with codice_tributo 1040:
  1. Find matching F24 payment:
     - Same codice_tributo (1040)
     - Same periodo_riferimento (month/year)
     - Amount match (exact or within tolerance)
  
  2. If match found:
     - Check date: was F24 payment on or before the date declared in 770?
     - Check amount: exact match or discrepancy?
  
  3. If no match:
     - Flag as "payment not found"
     - Could be: missing F24 from data room, different codice tributo, compensation
```

**Output:**
```json
{
  "fiscal_year": 2023,
  "total_770_ritenute_1040": 18000.00,
  "total_f24_payments_1040": 17500.00,
  "delta": 500.00,
  "matches": [
    {
      "periodo": "01/2023",
      "770_amount": 1500.00,
      "f24_amount": 1500.00,
      "f24_date": "16/02/2023",
      "770_date": "16/02/2023",
      "status": "OK",
      "notes": null
    }
  ],
  "unmatched_770": [],
  "unmatched_f24": [],
  "late_payments": [],
  "findings": []
}
```

**Acceptance criteria:**
- Matches by codice tributo + periodo
- Tolerates small rounding differences (<€1)
- Flags late payments (F24 date > legal deadline, typically 16th of following month)
- Flags missing payments
- Handles compensazioni (F24 with crediti offsetting debiti)
- Summary statistics per year

---

### 7. `prompts/extract_iva.md`

**Purpose:** Extract data from Dichiarazione IVA annuale.

**Lower priority** than the above — the Chemaxia report focuses more on IRES/IRAP. But needed for completeness of the formal verification tables.

**Key fields:**
```
metadata:
  - modello, anno_imposta, data_presentazione
  - dichiarazione_integrativa

# Enough for formal verification and basic cross-reference:
vp_operazioni_attive: total taxable supplies
vp_operazioni_passive: total taxable purchases
vl_iva_dovuta: IVA due
vl_iva_credito: IVA credit
vl_iva_debito_annuale: annual IVA balance
vx_iva_a_debito: amount to pay
vx_iva_a_credito: credit to carry forward
```

**Acceptance criteria:**
- Enough to populate the IVA row in formal verification tables
- Basic IVA position (debito/credito) for each year

---

### 8. `scripts/report_generator.py`

**Purpose:** Generate a draft DD report in .docx format matching the law firm's style.

**Input:**
- `analysis/formal_tables.json` — statute calculator output
- `analysis/cross_ref.json` — RF4↔CE results
- `analysis/rf_trend.json` — multi-year RF analysis
- `analysis/inerenza.json` — IRES↔IRAP findings
- `analysis/770_f24.json` — payment verification

**Output:** A .docx file structured like the Chemaxia report:

```
1. Executive Summary
   - Entity overview (from metadata)
   - Scope of DD (fiscal years, document types reviewed)
   - Key findings summary
   - Risk rating (high/medium/low for each area)

2. Verifiche di carattere formale
   - Table: filing status per tax type per year
   - Table: assessment deadlines and status
   - Commentary on any late filings or open years

3. Verifiche di carattere sostanziale
   3.1 IRES
       - RF4↔CE correspondence (per year)
       - RF trend analysis highlights
       - Key variazioni in aumento
   3.2 IRAP
       - Base imponibile trend
       - Inerenza findings (the star section)
       - Exposure quantification
   3.3 IVA
       - IVA position summary
   3.4 Sostituto d'imposta (770/F24)
       - Payment verification results
       - Any late or missing payments

4. Conclusioni e raccomandazioni
   - Total estimated exposure
   - Suggested SPA language (indemnity clauses)
   - Areas for further investigation
```

**Implementation:** Use Claude API to write the narrative sections. Pass the structured data + a writing prompt that matches the law firm's tone (formal Italian, precise, citing specific rigo numbers and amounts). Use python-docx for formatting.

**CLI:**
```bash
python report_generator.py \
  --formal analysis/formal_tables.json \
  --crossref analysis/cross_ref.json \
  --trend analysis/rf_trend.json \
  --inerenza analysis/inerenza.json \
  --payment analysis/770_f24.json \
  --entity "Chemaxia S.r.l." \
  --reference-date 2026-02-10 \
  -o output/draft_report.docx
```

**Acceptance criteria:**
- Produces a readable .docx
- All tables properly formatted with Italian number formatting (1.234,56)
- Narrative sections in formal Italian
- Report structure matches Chemaxia report template
- All amounts are traceable to source extractions (rigo references)
- Lawyer can open in Word, edit tracked changes, and finalize

---

### 9. `scripts/run_extraction.sh`

**Purpose:** Convenience script that runs pdf_extractor.py on every PDF in an engagement folder.

```bash
#!/bin/bash
# Usage: ./run_extraction.sh engagement_chemaxia/

ENGAGEMENT_DIR=$1
EXTRACTED_DIR="$ENGAGEMENT_DIR/extracted"
mkdir -p "$EXTRACTED_DIR"

# Redditi SC (IRES)
for f in "$ENGAGEMENT_DIR/input/C1_ires/"*.pdf; do
  name=$(basename "$f" .pdf)
  echo "Extracting IRES: $name"
  python scripts/pdf_extractor.py "$f" -t redditi_sc \
    -o "$EXTRACTED_DIR/${name}_redditi_sc.json" --verbose
done

# IRAP
for f in "$ENGAGEMENT_DIR/input/C2_irap/"*.pdf; do
  name=$(basename "$f" .pdf)
  echo "Extracting IRAP: $name"
  python scripts/pdf_extractor.py "$f" -t irap \
    -o "$EXTRACTED_DIR/${name}_irap.json" --verbose
done

# Bilanci
for f in "$ENGAGEMENT_DIR/input/A1_bilanci/"*.pdf; do
  name=$(basename "$f" .pdf)
  echo "Extracting Bilancio: $name"
  python scripts/pdf_extractor.py "$f" -t bilancio \
    -o "$EXTRACTED_DIR/${name}_bilancio.json" --verbose
done

# 770
for f in "$ENGAGEMENT_DIR/input/F1_770_autonomi/"*.pdf; do
  name=$(basename "$f" .pdf)
  echo "Extracting 770: $name"
  python scripts/pdf_extractor.py "$f" -t 770 \
    -o "$EXTRACTED_DIR/${name}_770.json" --verbose
done

# F24
for f in "$ENGAGEMENT_DIR/input/F3_f24/"*.pdf; do
  name=$(basename "$f" .pdf)
  echo "Extracting F24: $name"
  python scripts/pdf_extractor.py "$f" -t f24 \
    -o "$EXTRACTED_DIR/${name}_f24.json" --verbose
done

# IVA
for f in "$ENGAGEMENT_DIR/input/D_iva/"*.pdf; do
  name=$(basename "$f" .pdf)
  echo "Extracting IVA: $name"
  python scripts/pdf_extractor.py "$f" -t iva \
    -o "$EXTRACTED_DIR/${name}_iva.json" --verbose
done

echo ""
echo "Done. Extracted files in: $EXTRACTED_DIR"
ls -la "$EXTRACTED_DIR"
```

---

## Build order

This is the recommended sequence. Each step unlocks new DD capabilities.

| Priority | Component | Unlocks | Est. hours |
|----------|-----------|---------|------------|
| 1 | `extract_irap.md` | IRAP extraction → inerenza check possible | 3h |
| 2 | `inerenza_checker.py` | The star finding — IRES↔IRAP comparison | 4h |
| 3 | `rf_trend.py` | Multi-year RF analysis + RF118-120 cross-check | 4h |
| 4 | `extract_770.md` | 770 extraction → payment verification possible | 3h |
| 5 | `extract_f24.md` | F24 extraction → payment verification possible | 2h |
| 6 | `cross_ref_770_f24.py` | 770↔F24 payment matching | 3h |
| 7 | `extract_iva.md` | IVA extraction → completes formal tables | 3h |
| 8 | `report_generator.py` | Draft .docx output | 6h |
| 9 | `run_extraction.sh` | One-command extraction | 0.5h |
| **Total** | | | **~28.5h** |

## Validation

The ground truth is the Chemaxia DD report (17 pages). For every component, validate against this report:

- **Statute calculator:** 61/61 ✅ already validated
- **RF4↔CE:** Compare against Chemaxia report section 3
- **RF trend:** Compare against the tables in the report
- **Inerenza:** Must find €8,500 (FY2019) → €23,700 (FY2023) rising trend
- **Report generator:** Side-by-side comparison with Chemaxia report format

## Environment

```bash
# .env file
ANTHROPIC_API_KEY=sk-ant-...

# Dependencies
pip install anthropic python-docx openpyxl

# Run any script
python scripts/[script].py --help
```

## Notes for Claude Code

- All scripts should follow the same pattern as existing ones: argparse CLI, --verbose flag, --output flag, logging to logs/ directory
- All prompts should follow the same structure as extract_redditi_sc.md: system prompt section + user prompt section, JSON output schema, extraction rules
- Italian number formatting everywhere: dots = thousands, commas = decimals. JSON output uses standard decimals (12345.67)
- Null vs zero distinction matters. Empty/"---" = null. Explicit zero = 0.
- Every script should be independently testable from the terminal
- Use Claude Sonnet for extraction (best cost/quality balance). use a cheaper alternativefor F24s (simple documents, many of them)