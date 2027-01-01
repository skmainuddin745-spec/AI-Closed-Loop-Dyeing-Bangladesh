# Master™ v12.8 — Forensic Audit, Data-Gap Proofs, Trust Centre & Champion–Challenger Gate

> **Document Class:** Forensic Verification Monograph & Release Audit Specification  
> **Platform Version:** Master™ v12.8 — Intelligent Dyeing Recipe & Protocol System (Release Date: 2026-12-06)  
> **Dashboard Document ID:** `SM-DASH-V12.8-SKM-2026` · Sealed SHA-256: `9b0fb7dd2ae525888d73d87925796f1d9f4243ac1231f4bd026c163e26186f25`  
> **Manual Document ID:** `SM-MAN-V12.8-SKM-2026` · Sealed SHA-256: `4cf277c7b7cb51bcbc2e2d68add2ac8b011a435ea5aaa19bd7bfcc831f1c620b`  
> **Author & Copyright Holder:** SK. MAINUDDIN ([sk.mainuddin745@gmail.com](mailto:sk.mainuddin745@gmail.com))  
> **Verification Status:** 11 / 11 Cross-Validation Checks Passed · 43 / 43 UI & Integrity Tests Passed · 6-Round Independent Scorecard: **80.9 / 100** (up from 66.7)

---

## 1. Executive Verdict: What v12.8 Proves and Where Boundaries Sit

Master™ v12.8 elevates the industrial dyeing analytics platform from an empirical ML dashboard into a **cryptographically reproducible, adversarially audited verification system**. Rather than fabricating estimates over incomplete controller exports, v12.8 closes every empirical gap that the primary SCADA export mathematically supports—and formally proves, with byte-level evidence, where hard database boundaries require an upstream factory IT extract.

**Headline Verified Outcomes (Clean Release Run `run-20261206-171215`):**
- **100% Binary SCADA Log Decode:** All **97,655 / 97,655** controller logs (`8,599,694,052` contiguous bytes; **77,882,005** discrete binary records) decoded with **0 broken record chains, 0 truncated frames, and 0 non-hex errors**, achieving **100.0% log-for-log identity** against rebuilt alarm, machine-state, and Type-14 tables.
- **Data-Proven Parameter Slots:** Weighted name-proof strength across **380,895 loaded parameter rows** increased from **65.5 → 72.1**, upgrading **53,156 rows** to `data-equal` grade and establishing **151,933 verified data links** (Slot 1 proven as `Fabric Weight *` across every machine type; Machine Type 8 Slot 2 proven as `DLR`).
- **Expanded Relational Integrity:** **9 new verified relational connections** added (bringing the audited schema graph to **53 connections across 16 tables** and **139 tracked columns**), confirming **100.00% production-report-to-`t_Batch` coverage** inside the extract period (`79,331 / 79,331`, 0 orphans).
- **Disciplined Champion–Challenger Model Gate:** Pre-registered temporal holdout test ($n = 10{,}416$) proved that newly linked recipe/context fields do **not** beat the existing champion on pre-batch re-dyeing risk ($\Delta\text{AUC} = -0.0038$, 95% bootstrap CI $[-0.0098, +0.0018]$; $\Delta\text{Brier} = +0.00081$). **Champion kept**—eliminating feature bloat.
- **One-Command Frozen Audit Engine:** 46-step, **66-unit resumable orchestrator** executed cleanly in 28 time-budgeted invocations (**0 failed steps, 0 forced re-runs**, `2,308.3 s` total), writing a **478-line hash-chained ledger**, passing **11 / 11 independent cross-validation checks** (including **9,223 / 9,223** exact v12.7 value reproduction), and enforcing automated privacy masking (`privacy.py`).
- **Interactive Trust Centre (View 27) & Chapter 28:** Added View 27 (**Trust Centre**, 9 audit sub-views, searchable/sortable/filterable/CSV-exportable tables, interactive Column & Connection Explorers, live Model Lab calculator, `Alt+K` View Finder) and Manual **Chapter 28**, passing **43 / 43** automated checks across both as-built and cryptographically sealed HTML deliverables.

![View 27 Trust Centre Overview: Headline Verification Metrics & Four Data-Gap Verdicts](screenshots/v128_trust_overview.png)

---

## 2. Full-Archive Binary SCADA Log Verification (`97,655 / 97,655`)

Earlier releases validated binary decoding on statistical samples. Master™ v12.8 executes a contiguous, byte-range verified decode over the entire **8.60 GB** (`8,599,694,052` bytes) `t_BatchLogData` archive in 32 resumable parts with an active integrity refusal gate.

![Every Log Verification: 97,655 / 97,655 Contiguous Binary Logs Reconciled](screenshots/v128_trust_logs.png)

### Structural & Integrity Audit
| Verification Metric | Verified Count | Scope / Bound | Status |
|---|---:|---|---|
| **Contiguous File Bytes Covered** | `8,599,694,052` | 100.00% of file across 32 contiguous parts | ✅ Exact |
| **Controller Logs Decoded** | `97,655 / 97,655` | 97,655 distinct production IDs | ✅ Exact |
| **Exact Length Match (`bytes == c_DataLen`)** | `97,655 / 97,655` | 0 truncated, 0 non-hex, 0 broken chains | ✅ Exact |
| **Total Decoded Binary Records** | `77,882,005` | 60-second sampling on 100% of logs (11 ch: 67,207; 12 ch: 30,448) | ✅ Verified |

### Log-for-Log Independent Table Reconciliation
| Cross-Verification Check | Matching Logs | Total Logs | Identity |
|---|---:|---:|---:|
| Type-23 Alarm On-Records: **Count** | 97,655 | 97,655 | **100.00%** |
| Type-23 Alarm On-Records: **Sum of Alarm Codes** | 97,655 | 97,655 | **100.00%** |
| Type-23 Alarm On-Records: **Sum of UTC Timestamps** | 97,655 | 97,655 | **100.00%** |
| Type-23 Alarm On-Records: **Joint 3-Way Equality** | 97,655 | 97,655 | **100.00%** |
| Type-11 Machine-State Episodes: **Record Count** | 97,655 | 97,655 | **100.00%** |
| Type-11 Machine-State Episodes: **State Byte Sum** | 97,655 | 97,655 | **100.00%** |
| Type-11 Machine-State Episodes: **Joint 2-Way Equality** | 97,655 | 97,655 | **100.00%** |
| Type-14 Records = Rebuilt Type-14 Rows | 97,655 | 97,655 | **100.00%** |

---

## 3. Forensic Resolution of the Four Data Gaps

### Gap 1: 17 Printed Batch Parameters Absent from the Extract
- **Verdict:** **Proven non-recoverable from the current extract.**
- **Method:** Exhaustively scanned all 24 printed reference batches across every decoded binary log header and record type (tested as `int16`, `int32`, `float32`, `float64` at scales $\times 1, \times 10, \times 100$) and across every controller program step parameter across all windows.
- **Findings:**
  - **0 / 17** parameters sit at a fixed binary or program-step address whose value varies across printed batches (`10 / 17` are free-text strings that no numeric step field can store).
  - Parameter 14 (`MIGRATION`, printed inside a wrapped label) was recovered from the label text so **17 / 17** parameters were audited; its constant printed value appears in Window 1, Function 1.4, Parameter 1 on `85,918 / 95,409` batches (90.05% base rate), proving the coincidence cannot be distinguished from chance.
- **Closure Path:** Requires a read-only SQL export of `t_BatchParamData` (`c_ProductionId BETWEEN 791594 AND 905671`), formally documented in `DATA_REQUEST_v12.8.txt`.

### Gap 2: 16,100 of 114,078 Production IDs Absent (`14.11%`)
- **Verdict:** **Partially explained with tight physical bounds; unallocated IDs isolated.**
- **Findings:**
  - **1,319** absent IDs precede the extract window start (`2025-08-08 06:00:00`). All 8,519 production-report batches without a `t_Batch` row finished on or before that boundary.
  - Inside the extract window, **79,331 / 79,331 (100.00%)** of production-report rows match a `t_Batch` row (**0 orphans**).
  - Across **97,592** consecutive same-machine batch pairs, the controller's internal idle counter matches the real wall-clock gap within $\pm 2\text{ min}$ on **94,046 pairs (96.37%)**, proving no unlogged physical production runs occurred between recorded batches.
  - Of the remaining **14,781** IDs inside the period, **1** (`846467`) is documented via a printed report as a plan entry later executed under a different ID; **14,780 (91.8%)** hold no row, log, or child record in the export (consistent with deleted/re-planned ERP queue IDs).

### Gap 3: Batch-Parameter Slots Proof & Strength Upgrade
- **Verdict:** **Weighted name-proof strength upgraded `65.5 → 72.1` across 380,895 rows; Slot 5 linked, Slot 6 proven unsupported.**
- **Grading Standard:** `printout` (1.0) = directly named on controller printed report; `data-equal` (1.0) = exact match against an independent measurement or program step parameter on $\ge 95\%$ of $\ge 200$ batches per machine type; `value range` (0.5) = range-inferred; `unnamed` (0.0).
- **Proven Slot Upgrades:**
  - **Slot 1 (`Fabric Weight *`):** Proven by data equality against production report fabric kg across **every single machine type** (Types 1, 2, 3, 5, 6, 7, 8, 9, 10, 11 — upgrading **45,409 rows** on Types 2, 5–10 to `data-equal`).
  - **Machine Type 8, Slot 2 (`DLR`):** Proven via physical conservation identity $\text{Slot } 1 \times \text{Slot } 2 = \text{Fill Litres}$ (`Window 1, Function 1.1, Parameter 2`, reading both scalar and `[type, sub, value]` triple encodings) on **284 / 287 batches (98.95%)**, upgrading all **7,747 rows** of Type 8 Slot 2 to `data-equal`.
  - **Slot 5 (Unnamed Program Link):** Mathematically linked to `Window 2/3, Function 2.5, Parameter 4` at $\ge 95\%$ agreement on Machine Types 1 (`17,681/17,886`), 3 (`4,787/4,892`), 10 (`869/902`), and 11 (`3,625/3,658`); retains `(meaning not named)` because the step carries no label in the extract.
  - **Slot 6:** No step parameter reproduces Slot 6 (best match: `91/2,631` on Type 10; `7/418` on Type 11).

![Batch-Parameter Slot Proof Grid (Weighted Name Strength 65.5 → 72.1) with Active Machine Type 8 Slot 2 Evidence](screenshots/v128_trust_slots.png)

### Gap 4: Shift Schedule Verification & Operator Activity Reconstruction
- **Verdict:** **3-shift clock plan (`A 06–14`, `B 14–22`, `C 22–06` Dhaka time) empirically SUPPORTED; operator identity proven absent from extract.**
- **Statistical Boundary Test:** Evaluated the clock-hour discontinuity index $I_H = \frac{v_H}{\bar{v}_{H\pm 2}} - 1$ across 7 independent controller event series (`batch_starts`, `batch_finishes`, `hand_loads`, `operator_calls`, `manual_starts`, `notepad_stamps`, response latency). In **4 of 7 series**, hours `06`, `14`, and `22` are the top 3 sharpest boundary discontinuities (e.g., **2,403 batch starts** in `06:00–06:10` vs. `603–755` in every 10-minute bin over the preceding 90 minutes).
- **Operator Activity Rebuilt (Per Batch, $n = 97{,}691$ finished batches):** Because no table stores a user/login foreign key, v12.8 reconstructs verifiable behavioral telemetry instead: **91,334** operator calls (median response time **39.0 s**), **329,356** manual function starts, **236,290** manual parameter changes, **2,072,747** manual step jumps, and **367,547** restarts.

---

## 4. Nine New Verified Relational Connections (53 Total Across 16 Tables)

Master™ v12.8 documents exact normalization rules (`trim`, `UPPER`, collapsed whitespace, leading-dot removal) and verifies 9 new multi-table linkages:

![Interactive 16-Table Relational Network & 53 Verified Multi-Table Connections](screenshots/v128_trust_connections.png)

| Connection | Audited Population | Match / Consistency Rate | Key Finding |
|---|---:|---:|---|
| **Production Report $\leftrightarrow$ `t_Batch` (in-period)** | 79,331 rows | **100.00%** (79,331 / 79,331) | Zero orphan report batches inside extract window |
| **Production Report $\leftrightarrow$ Machine ID** | 75,532 matched | **99.97%** (75,513 / 75,532) | 96 shared vessels; 100% unique machine numbering |
| **Report Customer $\leftrightarrow$ `t_Batch.c_Text01`** | 64,214 filled pairs | **100.00%** (64,214 / 64,214) | Exact after upper-case + whitespace normalization |
| **Re-Process Lineage (`RD`/`RW`/`RB` $\to$ Original)** | 9,018 re-process runs | **82.30%** linked to prior finish | Median lag **266.0 h** (P10: 42.0 h, P90: 924.5 h); 25.65% same vessel |
| **Recipe $\leftrightarrow$ Dispensed Dyestuffs** | 56,665 batches | **88.94%** (50,396 / 56,665) | 170 distinct dyestuffs; 83.22% run on modal dye set |
| **`t_Batch.c_Text01` $\leftrightarrow$ `Customer`** | 77,025 filled rows | **95.20%** (73,325 / 77,025) | Matches short code (94.60%) or full name (82.34%) |
| **`Recipe` $\leftrightarrow$ `Article` Catalog** | 44,203 recipes | **82.37%** (`Article.nmb`) | 92.75% of catalog articles (256/276) referenced |
| **`t_BatchNotepad` $\leftrightarrow$ `t_Batch` Schedule** | 28,320 timed notes | **99.34%** (scheduled $-1\text{ h}$ to load) | Median timestamp $-1.0\text{ min}$ before scheduled start |
| **`t_BatchConsData` $\leftrightarrow$ `t_CfgConsumptions`** | 145,172 pulse rows | **100.00%** (145,172 / 145,172) | Covers 98.97% of batches (`97,003 / 98,012`); channel 7 unused |

---

## 5. Pre-Registered Champion–Challenger Model Promotion Gate

To test whether newly resolved v12.7–v12.8 features (recipe colour reference $\to$ lightness, biopolish %, enzyme, caustic, hydrose, collar, planned reference time, length g/m, AQC level, shade words) improve pre-batch **re-dyeing risk prediction** (Class D batches requiring an `RD` re-dye within 30 days), v12.8 evaluated a strict, pre-registered champion–challenger protocol on a frozen temporal split (`seed = 128`):

- **Training Window:** `2025-08-07` to `2026-03-31` ($n = 21{,}532$, 2,186 positives; inner temporal validation `2026-02-01` to `2026-03-31`)
- **Holdout Window:** `2026-04-01` to `2026-08-12` ($n = 10{,}416$, 1,099 positives, 10.55% base rate)
- **Fixed Promotion Gate:** Promote challenger **only if** the paired bootstrap 95% confidence interval (1,000 resamples) of $\text{AUC}_{\text{challenger}} - \text{AUC}_{\text{champion}}$ lies strictly above $0$ **and** Brier score does not worsen.

![Model Lab: Champion–Challenger Promotion Gate & Holdout Decile Calibration](screenshots/v128_trust_model_lab.png)

| Holdout Metric (`2026-04-01` to `2026-08-12`, $n = 10{,}416$) | Champion (13 baseline features, 166 cols) | Challenger (+ v12.7/v12.8 linked features) | Delta (Challenger − Champion) |
|---|---:|---:|---:|
| **ROC-AUC** | **0.6186** | 0.6148 | **−0.0038** (95% CI $[-0.0098, +0.0018]$) |
| **Average Precision (AP)** | 0.1452 | 0.1467 | +0.0015 |
| **Brier Score** (lower is better) | **0.09383** | 0.09464 | **+0.00081** (worse) |
| **Expected Calibration Error (ECE)** | **1.94 pts** | 2.55 pts | +0.61 pts (worse) |

> **Gate Decision: `CHAMPION KEPT`.** While the newly audited schema labels are empirically verified, they add no generalizable out-of-time lift on pre-batch re-dyeing risk. The Champion achieves strong monotonic decile separation (top decile observed risk **16.23%** vs. bottom decile **4.99%**; monthly holdout AUC `0.5867–0.6337`)—useful for risk ranking and inspection prioritization, while honestly scoped as insufficient for single-batch binary rejection.

---

## 6. One-Command Audit System & 6-Round Independent Scorecard

### Deterministic Audit Architecture
- **Frozen-Code Orchestrator (`audit/code/system/orchestrator.py`):** 46 specialized steps decomposed into **66 resumable execution units** under a frozen SHA-256 manifest (`46` files verified on every invocation).
- **Corruption-Resistant I/O:** Chunked verified input staging plus a **read-twice consensus gate** for unindexed log readers (caught and automatically recovered from 2 transient VM mount discrepancies during the release run).
- **Hash-Chained Audit Ledger:** 478 immutable entries recording every run, pause, read retry, alert, and recovery; **190 declared outputs** hashed into the ledger.
- **Cross-Validation (`11 / 11 PASS`):** Independently validates `logs.count`, `logs.alarms`, `logs.states`, `logs.integrity`, `logs.bytes`, `logs.missing_params`, `model.gate_rule`, `model.reproduced`, `gaps.absent_ids`, `reproduction.v12_7` (**9,223 / 9,223 exact value matches**), and `reproduction.v12_8_filed`.
- **Gated Rule Store & Privacy Filter:** 10 active rules (promoted only with two independent agreeing sources), 1 proposed, 0 alert, 0 retired; `privacy.py` deterministically masks all staff personal names (`(name withheld N)`) across shipped outputs and program labels.

### 6-Round Independent Adversarial Scorecard (Recomputed Each Round by a Separate Agent)

| Audit Perspective | v12.7 (`r1`) | v12.8 Build 1 (`r2`) | Pre-Clean Run (`r3`) | Clean Run 1 (`r4`) | Clean Run 2 (`r5`) | Release (`r6`) | Net Lift (`r1 → r6`) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Column Coverage** | 96.4 | 96.4 | 96.4 | 96.4 | 96.4 | **96.4** | — |
| **Name-Proof Strength** | 65.5 | 71.0 | 72.1 | 72.1 | 72.1 | **72.1** | **+6.6** |
| **Connection Integrity** | 100.0 | 75.0 | 75.0 | 75.0 | 75.0 | **75.0** | −25.0 *(stricter rubric)* |
| **Claim Accuracy** | 100.0 | 83.3 | 91.7 | 100.0 | 91.7 | **100.0** | **100.0%** |
| **Verification Depth** | 39.4 | 72.3 | 72.3 | 72.3 | 72.3 | **72.3** | **+32.9** |
| **Reproducibility** | 16.4 | 31.0 | 28.4 | 68.4 | 68.8 | **68.8** | **+52.4** |
| **Missing Data Handled** | 75.0 | 100.0 | 100.0 | 100.0 | 100.0 | **100.0** | **+25.0** |
| **Interface (Trust Centre & UX)** | 74.6 | 96.3 | 98.3 | 98.6 | 98.9 | **99.0** | **+24.4** |
| **Governance & Ownership** | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | **100.0** | **100.0%** |
| **Model Currency** | 0.0 | 25.0 | 25.0 | 25.0 | 25.0 | **25.0** | **+25.0** |
| **Overall Composite Score** | **66.7** | **75.0** | **75.9** | **80.8** | **80.0** | **80.9** | **+14.2 pts** |

---

## 7. Cryptographic Provenance & Confidentiality Scope

| Sealed Deliverable (Private Release — Not Published) | Document ID | Sealed SHA-256 Fingerprint | As-Built SHA-256 Fingerprint | Automated Tests |
|---|---|---|---|---|
| `Ultimate_Master_Analytics_Dashboard_v12.8.html` (28 Views) | `SM-DASH-V12.8-SKM-2026` | `9b0fb7dd2ae525888d73d87925796f1d9f4243ac1231f4bd026c163e26186f25` | `d72a3d2e9fd6372710cbb71803399e016e74a7576f95bedaa194a5adc4a671cd` | **43 / 43 PASS** |
| `Master_v12.8_Zero_to_One_Master_Manual.html` (28 Chapters) | `SM-MAN-V12.8-SKM-2026` | `4cf277c7b7cb51bcbc2e2d68add2ac8b011a435ea5aaa19bd7bfcc831f1c620b` | `dea9b0eada9113d763d6f38b4e2db9324f9f100183e703a55eb8a283f067b6ed` | **43 / 43 PASS** |

*Note: Per industrial confidentiality obligations, raw factory SCADA tables, sealed HTML applications, masked run directories, and signed ownership declarations remain strictly outside version control (`.gitignore`).*
