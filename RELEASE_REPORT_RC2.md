# NPT V26.9.3-RC2 — Independent Final Engineering & Software Audit of RC1, corrected release candidate and production-readiness audit

**Date:** 2026-12-03 · **Request:** owner message "NPT V26.9.3-RC1 — Independent Final Engineering & Software Audit" (2026-12-03 10:01 UTC)
**Authority:** owner standing authority of 2026-12-03. Production approval remains the owner's decision.
**Release candidate:** `NPT_V26_9_3_RC2.html`, build label `V26.9.3-RC2` · SHA-256 **`69799aac4af13f7aaf49b256516239a7f9cd2b3ffa11569cc4ed1c1b263a832f`**
**Baseline:** `NPT_V26_9_2_REHAB_R7.html` (`31e72e9d…873cbc`), the last verified working candidate. RC2 is rebuilt from the Mother File with the R7 build specification plus the RC2 corrections (`build/spec_rc2.json`).
**Mother File:** `NPT_V26_9_2.html` unchanged (`91e5c32a2aa4ae000c2ab89f54823d75492ea2c4879c010ce5942bc89be2721a`, checked before and after).
**Rollback:** `rollback/NPT_V26_9_2_REHAB_R7_ROLLBACK.html` (byte-identical to the R7 release).

Every result below comes from automated runs in headless Chromium (Playwright), signed in through the local Owner gate, unless it is labelled *static* (read from the code, not run). No product specification was invented.

---

## 1. Verdict

| Item | Result |
|---|---|
| `NPT_V26_9_3_RC1.html` (Gemini) as a release candidate | **FAIL — not an application.** 2,120 bytes (R7 is 5.06 MB). See §2 |
| Gemini claims in the RC1 manifest | 0 of 7 implemented in a working application (§2.2) |
| Gemini's three RC1 functions | 1 correct, 1 unsafe with NPT's data convention, 1 fails open (§4) |
| Owner PDF (R7 Document Pack, Nilphamari) | Reproduced exactly (17 pages, footer-only pages 2, 6, 12). 9 defects traced to source (§3) |
| RC2 corrections | 11 defects fixed at the root (§3, including RC2-E04 inverter formula and RC2-C01 quotation price), RC2 acceptance suite 23 PASS |
| BOQ, quotation, totals | Reconciled to the taka on the Nilphamari scenario; same price on every customer document (§8) |
| Regression (R7 suites on RC2) | 99 PASS / 0 FAIL in 6 R7 suites; QA self-test 25 PASS, 1 PARTIAL (unchanged from R7); 63 routes, 0 errors; build integrity 0 mismatches |
| Software release | **RC2 is release-ready as software** on Chromium: all automated suites PASS, no open software defect found |
| Production approval | **Owner decision.** Nilphamari engineering acceptance stays BLOCKED until the PV module, inverter and battery models are known (§9.2); Firefox/Safari not tested (§10) |

---

## 2. Source verification of RC1

### 2.1 What the file is
`NPT_V26_9_3_RC1.html` · SHA-256 `1776746478a1065c19f7cd68fb20de269462cab0de40e324ff287dab5af64e02` · 2,120 bytes · 50 lines.

It contains only:
- `<script id="npt-v2693-manifest">` — `NPT_VERSION_MANIFEST` naming the parent R7 (correct hash) and listing seven changes;
- `<script id="npt-v2693-engineering-core">` — a `const NPT_ENGINEERING` with three functions that nothing calls;
- `<h1>NPT V26.9.3-RC1 Working Candidate</h1><p>Engineering corrections applied. UI navigation preserved (21 tabs).</p>`.

There is no navigation, no tab, no CRM, BOQ, quotation, SLD, 2D/3D, print engine, storage, build manifest or Master Editing. Opening it shows one heading. The text "UI navigation preserved (21 tabs)" is not true of this file. No R7-RC2 file and no datasheet was uploaded with it.

### 2.2 Claims against evidence

| RC1 manifest claim | In RC1 | In R7 | RC2 |
|---|---|---|---|
| Snapshot architecture enforced for SLD, 2D/3D, BOQ, Quotation | No code | No (owner PDF shows 4 different systems) | **Implemented** — `NPT_MASTER_SNAPSHOT` (§3, D01) |
| Manufacturer-datasheet DC/AC validation, warning/block tiers | Uncalled function, fails open on missing data | INFO only (datasheet C10) | **Implemented** — E01/E03 |
| Explicit Tmin and coefficient-based Voc for asymmetric strings (11+10+10) | Uncalled function, sign hazard | Correct per-module value, string value not shown | **Label corrected** — E02 |
| BMS sizing Essential (0.74 kW) vs Peak (3.34 kW) | Nothing | Energy only | Verified (§4); power check needs datasheets |
| 2D fit SI-unit consistency, orientation, setback | Nothing | Site Survey is ft-consistent (static + runtime fit) | 2D/roof fit now gated (D01) |
| A4 dynamic pagination with WebGL capture adapters | Nothing | Footer-only pages; WebGL capture blank | **Fixed** — P01/P02/P03 |
| Commercial guard for valid zero-cost items | Nothing | not examined beyond R7 suites | NOT TESTED (no change) |

**Conclusion:** none of the RC1 PASS claims can be verified because the file is not an application. Useful ideas were re-implemented and verified in RC2; nothing was copied unverified.

---

## 3. Defect and correction register

Severity: CRITICAL = wrong engineering or customer data can be issued; MAJOR = wrong or missing output; MINOR = cosmetic.

| ID | Sev | Defect (evidence) | Root cause | Correction | Test |
|---|---|---|---|---|---|
| RC1-01 | CRITICAL | RC1 is a 2 KB stub, not an application | Gemini delivered a manifest instead of a build | Not used. RC2 built from R7 | §2 |
| RC2-D01 | CRITICAL | Owner PDF of one project shows Quotation 30 × 650 Wp / 3.93 kW, SLD 31 × 650 Wp / 20 kW / 20.48 kWh, 2D CAD 24 × 580 Wp "Does not fit", 3D 15 × 580 Wp 8.70 kWp tilt 12°, schematic 10 kW, structure tilt 20° vs site 10° | The Document Pack composes 13 sections from five independent module states (core engine, Engineering Studio, Site Survey, Structural CAD, V21 visual studio) with no comparison and no approved master | New module `npt.eng.master-snapshot` (`NPT_MASTER_SNAPSHOT`): approve one engineering source as master (revision, time, approver, history); compare every printed source; list differences with both values; block Document Pack PDF/DOCX and Studio quotation print (DRAFT authorisation possible, recorded, DRAFT strip on every affected page); every section carries the master revision line; "Apply master to drawings" updates only drawing inputs | A1–A8 |
| RC2-D02 | MAJOR | After a reload the 2D/3D/schematic return to demo values (12 × 8 m, 24 × 580 Wp, 10 kW) and never follow the project again | V21 inputs are not stored, but the "already synced" signature `npt_v21_projsig` is; the sync compares only the signature | Sync counts as done only if the drawing inputs still hold the project values | A7, A7b |
| RC2-E01 | CRITICAL | Studio quotation 19.5 kWp DC on a 3.93 kW inverter (DC/AC 4.96) printed without warning | Studio auto inverter = coincident peak ÷ 0.85, never compared with PV | Shared DC/AC screening in Studio warnings (BLOCKED / REVIEW) and in the gate; inverter below peak load (hybrid / off-grid) blocked | B1–B3 |
| RC2-E04 | CRITICAL | Studio's own default design was BLOCKED by its own check (sample loads: 8.45 kWp on 3.93 kW, DC/AC 2.15) | Auto inverter = coincident peak ÷ 0.85, PV never considered | Owner-authorised (2026-12-03): auto inverter = max(peak ÷ 0.85, PV kWp ÷ 1.30). Manual override unchanged; 1.30 is a labelled assumption (A-02) | B5: 8.45 kWp → 6.5 kW, DC/AC 1.30 |
| RC2-C01 | MAJOR | Studio quotation printed the core grand total whenever only kWp matched, even for a different inverter or battery | Price fallback compared kWp only | Reuse the core price only if kWp, inverter and battery all match | t_audit C01 (§8.3) |
| RC2-E02 | MAJOR | SLD note "Temperature-corrected Voc estimate: 52.59 V" — a per-module value read as the string voltage | Label | Now: Tmin, per-module Voc, longest string × Voc = 578.48 V vs limit 600 V | A6c |
| RC2-E03 | MAJOR | No place for the manufacturer maximum PV input; DC/AC only INFO | Datasheet registry field list | Optional inverter field "Maximum PV input power (DC)"; C10 becomes PASS/FAIL when entered; `dcac()` uses it instead of the screening limits | static + p10 regression |
| RC2-P01 | MAJOR | Footer-only A4 sheets (owner PDF pages 2, 6, 12) | Section content + 5-line contact footer (break-inside:avoid) exceeded one sheet; site and 3D images uncapped | Compact print footer; drawings capped at 118 mm (img) / 135 mm (svg) in the package print | A6b: 17 → 14 pages, 0 footer-only |
| RC2-P02 | MINOR | Quotation section repeated its own letterhead "NORTHERN POWER TECH / Solar PV Engineering…" and a second address line under the corporate head/foot (Rule of One) | Studio quotation HTML is reused verbatim | Package section removes the duplicated letterhead and address line; the standalone Studio print keeps them | A6 PDF page 1 |
| RC2-P03 | MAJOR | WebGL capture blank: Master 3D viewport → `toDataURL` gives 1 colour, 0 opaque pixels | `WebGLRenderer` created without `preserveDrawingBuffer` | `preserveDrawingBuffer:true` on the three WebGL renderers | probe: R7 1 colour / 0 opaque samples (blank) → RC2 276 colours / 4555 opaque samples (image captured) — PASS |
| RC2-P04 | MINOR | Pack status "All four sections have content." for 13 sections | Stale text | Counts the sections | static |

Not changed (reported only):
- **Company address**: the Studio quotation footer says "Gobindaganj, Gaibandha · 01334-003086" while the corporate footer names the Dhaka head office. Company Profile data, owner to confirm.
- **Structure geometry**: Structural CAD and V21 use a 1.134 × 2.278 m module footprint (580 Wp class) for 650 Wp modules unless Settings hold the real module size. Needs the module datasheet.

---

## 4. Calculation verification evidence

Independent hand calculations (`evidence/verify_eng.js`, output `evidence/engineering_verification.json`). Formula basis: cold-corrected open-circuit voltage per IEC 62548, Voc,max = N × Voc,STC × (1 + β_Voc × (Tmin − 25 °C)), β_Voc negative.

| # | Check | Expected | Got | Verdict |
|---|---|---|---|---|
| V1 | RC1 `calculateVoc(49.8, −0.28, 5, 11)` | 578.48 V | 578.48 V | PASS |
| V2 | RC1 `calculateVoc` with NPT's stored coefficient (+0.28, positive magnitude) | 578.48 V | 517.12 V (−10.6 %, non-conservative) | **FAIL** — not adopted |
| V3 | Core engine Voc per module (R7/RC2) | 52.59 V | 52.59 V | PASS |
| V4 | String allocation, 31 modules, 600 V | 11 + 10 + 10 | 11 + 10 + 10 | PASS (MPPT fit needs inverter datasheet) |
| V5 | RC1 `validateDCAC(1.5, 4.96)` | BLOCK | BLOCK | PASS |
| V6 | RC1 `validateDCAC(undefined, NaN)` | not PASS | PASS | **FAIL** — fails open |
| V7 | Owner quotation 19.5 ÷ 3.93 | 4.96 → BLOCK | 4.96; R7 silent, RC2 BLOCKED | PASS (RC2) |
| V8 | Essential coincident load (8 fans × 75 W × 70 % + 15 LED × 12 W × 80 % + fridge 180 W) | 0.744 kW | 0.744 kW | PASS |
| V9 | Battery for essential load 4 h, DoD 90 %, η 95 % | 3.48 kWh | RC1 3.48 kWh · Studio 3.48 kWh | PASS (energy only) |
| V10 | Battery power vs essential load (BMS current × voltage) | ≥ 0.744 kW ÷ η_inv | not computed | **NOT TESTED** — needs battery datasheet |
| V11 | Backup scope: 3.48 kWh bank vs 3.34 kW coincident peak | must state "essential loads only" | — | INFO |
| V12 | 31 × 650 Wp | 20.15 kWp | 20.15 kWp | PASS |
| V13 | Core hybrid inverter 20 kW vs peak 7.81 kW | ≥ | 20 ≥ 7.81 | PASS |
| V14 | Core DC/AC 20.15 ÷ 20 | 1.01 | 1.01 | PASS |
| V15 | Inverter AC current, 20 kW, 3-phase 400 V | 28.87 A | 28.87 A | PASS |
| V16 | Schematic in the owner PDF "10 kW · 14.4 A" | 20 kW / 28.87 A | stale default | FAIL (R7) → PASS (RC2, A6) |
| V17 | Structure width 15 × 1.134 + 14 × 0.02 | 17.29 m | 17.29 m | PASS (module size itself unverified) |

Items that cannot be verified without manufacturer data (stay **BLOCKED**): MPPT voltage window and current per MPPT for the 11/10/10 strings, inverter maximum PV input, battery BMS continuous current, module dimensions for 650 Wp. Cable sizing, protection and earthing: unchanged from R7 (E-01…E-03 regression); the earthing ≤ 5 Ω source is still unverified (R7 roadmap R8-3).

---

## 5. Unified data integrity (Master Project Snapshot)

Where: **Quotation tab**, panel "Master Project Snapshot" above the Document Pack buttons. API `window.NPT_MASTER_SNAPSHOT`; storage `npt_master_snapshot_v1` (owned).

Flow: Approve snapshot (core engine or Engineering Studio; drawing sources cannot be approved) → compare → Apply master to drawings (drawing inputs only, logged with before/after) → print. A later change of the approved source is reported as *stale master* until re-approved (new revision, old revision kept in history). Engineering sources are never written by this panel.

| Test | Result | Evidence |
|---|---|---|
| A1 conflicts of the owner PDF are detected | PASS | blocking 12: block:MS-NONE, block:MS-SITE-TILT, block:MS-STRUCTURE-MODULES, block:MS-V21LAYOUT-MODULES, block:MS-V21LAYOUT-WP, block:MS-V21L |
| A1b snapshot panel visible in the Quotation tab with highlighted cells | PASS | {"vis":true,"bad":10,"text":"Master Project Snapshot — 12 blocking difference(s); official PDF / DOCX blocked\nSource\tModules (pcs)\tModule |
| A2 Document Pack PDF blocked while conflicts exist (Cancel) | PASS | printed=0 confirms=1 msg=MASTER SNAPSHOT CHECK — "Document Pack PDF" is blocked. |
| A2b Document Pack DOCX blocked while conflicts exist (Cancel) | PASS | {"cf":1,"dl":0} |
| A3 authorised DRAFT prints with DRAFT | PASS | NOT FOR ISSUE strips — printed=1 draftStrips=13 |
| A3b draft authorisation recorded | PASS | records=1 |
| A4 approve core engine → Rev 1, MS-NONE cleared | PASS | {"modules":31,"wp":650,"kwp":20.15,"inv":20,"batt":20.48,"tilt":20,"phase":3,"ml":2.278,"mw":1.134,"mode":"Hybrid"} |
| A4b drawing source cannot be approved as master | PASS | Only an engineering source (core engine or Engineering Studio) can be approved as the master. |
| A5 apply master to drawings removes every drawing conflict | PASS | changes=9 remaining=warn:MS-STRUCTURE-SPARE |
| A5b engineering sources untouched by apply | PASS | {"panels":31,"kwp":20.15,"inv":20} |
| A6 consistent pack prints without dialog and shows only master values | PASS | printed=1 confirms=0 stale= missing= |
| A6b no blank / footer-only pages | PASS | pages=14 orphan=[] |
| A6c SLD shows module and string Voc,max with limit | PASS | Cold-corrected Voc at Tmin 5 °C: 52.59 V per module; longest string 11 × 52. |
| A6d snapshot panel at 390 px phone width without page overflow | PASS | {"cardRight":367,"vw":390,"docW":390} |
| A7 master snapshot persists after reload | PASS | {"rev":1,"src":"core"} |
| A7b drawings still agree with the master after reload | PASS | codes=warn:MS-STRUCTURE-SPARE |
| A8 core change after approval is flagged as stale master | PASS | block:MS-STALE-TILT, warn:MS-STRUCTURE-SPARE |
| A8b re-approval → Rev 2, previous revision kept in history | PASS | {"rev":2,"hist":1,"tilt":15} |
| B1 Studio 19.5 kWp with manual 3.93 kW inverter override is reported BLOCKED (DC/AC 4.96) | PASS | 19.5 kWp / 3.93 kW / 3.48 kWh → REVIEW REQUIRED: BLOCKED — DC/AC ratio 4.96 (19.5 kWp ÷ 3.93 kW) is above the NPT screening limit 1.50. Incr |
| B2 snapshot check flags the Studio quotation DC/AC | PASS | MS-NONE, MS-SITE-WP, MS-SITE-TILT, MS-V21LAYOUT-MODULES, MS-V21LAYOUT-WP, MS-V21LAYOUT-KWP, MS-V21MODEL-MODULES, MS-V21MODEL-WP, MS-V21MODEL |
| B3 Studio quotation print blocked by the gate (Cancel) | PASS | {"n":0,"cf":1} |
| B5 RC2-E04 auto inverter = max(peak/0.85, DC/1.30), not BLOCKED | PASS | 8.45 kWp / 6.5 kW ratio 1.30 → Preliminary sizing calculated. Datasheet, site, structure and standards verification remain mandatory. |
| B4 Studio essential battery = 0.745 kW × 4 h ÷ (0.90 × 0.95) ≈ 3.49 kWh | PASS | {"crit":"0.74 kW","batt":"3.48 kWh","dc":"8.45 kWp","inv":"6.5 kW","warn":"Preliminary sizing calculated. Datasheet, site, structure and sta |

---

## 6. Visualisation, print and regression QA

### 6.1 Before / after Document Pack (same owner scenario)
| | R7 (before) | RC2 (after, master approved and applied) |
|---|---|---|
| File | `samples/BEFORE_R7_DocumentPack_Nilphamari.pdf` | `samples/AFTER_RC2_DocumentPack_Nilphamari.pdf` |
| Pages / footer-only pages | 17 / 3 (pages 2, 6, 12) — same as the owner's PDF | 14 / 0 (automatic detector: no footer-only or blank page) |
| Systems shown | 5 different (see D01) | one: 31 × 650 Wp = 20.15 kWp, 20 kW, 20.48 kWh, tilt 20°, 3-phase |
| Traceability | none | "Master snapshot Rev n · source · approved time · approver" on every section |
| Conflicting data | printed silently | blocked; authorised DRAFT prints "DRAFT — NOT FOR ISSUE" (`samples/RC2_DRAFT_authorised_with_conflicts.pdf`) |

Hidden-tab export: the package is generated from the Quotation tab while the 2D, 3D, schematic, SLD and structure studios are hidden; their drawings are present in the after PDF (A6) — PASS.
WebGL capture: R7 1 colour / 0 opaque samples (blank) → RC2 276 colours / 4555 opaque samples (image captured) — PASS.
A4 scaling, page order, headers/footers: checked on the after PDF (A6, A6b). Typography and tables: visual check of the rendered pages (evidence PNGs).

### 6.2 Regression
| Suite | PASS | FAIL / PARTIAL | INFO |
|---|---|---|---|
| RC2 acceptance (t_rc2) | 23 | 0 | 0 |
| Equipment datasheet registry (p10) | 16 | 0 | 0 |
| Module Exchange (p11) | 20 | 0 | 0 |
| Data safety / backup (p2) | 15 | 0 | 1 |
| Project Registry (p8) | 17 | 0 | 0 |
| Component Customizer (p9) | 18 | 0 | 0 |
| Print Center batch (p6) | 13 | 0 | 0 |
| Platform QA self-test (regress.sh) | 25 | 1 PARTIAL (same as R7) | 1 |
| Navigation: all routes opened | 63 routes | 0 errors | — |
| Build segment integrity | 459 segments / 52 modules | 0 mismatches | in-app rebuild 0 mismatches |
| Master Editing build from the app | OK | — | — |


### 6.3 Not tested
- Firefox, Edge, Safari: only Chromium is installed here (Edge shares the Chromium engine but was not run).
- Real printer output and the browser's own header/footer setting (the owner PDF shows the browser's URL/date line; switch off "Headers and footers" in the print dialog).
- Datasheet-based DC/AC path (`pdcMax` entered and verified): code path present, no runtime test with a real datasheet.
- Commercial guard for zero-cost items (RC1 claim): no change in RC2; R7 behaviour unchanged.

---

## 7. Decisions
1. **Studio inverter auto-sizing formula** — authorised by the owner on 2026-12-03 and implemented as RC2-E04 (max(peak ÷ 0.85, PV kWp ÷ 1.30)). Test B5 PASS.
2. **Production release** — owner decision. The only input still needed from the owner is the equipment models for Nilphamari (§9.2); everything else was completed without manual work.
3. **Company address** on the Studio quotation footer (Gobindaganj vs Dhaka head office) — Company Profile data; left as entered.

---

---

## 8. Final BOQ and quotation validation (Nilphamari, master = core engine, approved and applied)

Run: `qa/t_audit.js` (output `evidence/audit.json`). Values read from the running app, then recomputed independently.

### 8.1 BOQ lines (core engine, Settings rates)

| Line | Qty | Unit | Rate (Tk) | Amount (Tk) | Quantity source check |
|---|---|---|---|---|---|
| Solar panel | 31 | nos | 20,800 | 644,800 | = design 31 modules · PASS |
| Inverter | 20 | kW | 24,500 | 490,000 | = design 20 kW · PASS |
| LiFePO4 battery | 4 | nos | 92,160 | 368,640 | = 4 × 5.12 kWh = 20.48 kWh · PASS |
| Mounting structure | 20.15 | kWp | 6,500 | 130,975 | = 20.15 kWp · PASS |
| DC cable & protection | 20.15 | kWp | 4,500 | 90,675 | PASS |
| AC cable & protection | 1 | set | 23,750 | 23,750 | — |
| Backup DB & changeover | 1 | set | 14,000 | 14,000 | — |
| CT / smart meter | 1 | pcs | 12,000 | 12,000 | — |
| Battery rack & accessories | 1 | set | 28,000 | 28,000 | — |
| Earthing & lightning protection | 1 | set | 25,000 | 25,000 | — |
| Installation | 20.15 | kWp | 6,000 | 120,900 | PASS |
| Transport | 20.15 | kWp | 2,000 | 40,300 | PASS |
| Site survey & design | 1 | job | 8,000 | 8,000 | — |
| Testing & commissioning | 1 | job | 5,000 | 5,000 | — |
| Net metering documentation | 1 | job | 15,000 | 15,000 | — |

### 8.2 Totals

| Item | Formula | Recomputed | App | Result |
|---|---|---|---|---|
| Subtotal | Σ qty × rate | 2,017,040 | 2,017,040 | PASS |
| Contingency | 5 % × subtotal | 100,852 | 100,852 | PASS |
| Markup | 12 % × (subtotal + contingency) | 254,147.04 | 254,147.04 | PASS |
| VAT | Settings VAT rate | 0 | 0 | PASS (arithmetic) · VAT rate 0 % is a Settings value, see A-10 |
| Grand total | sum | 2,372,039.04 | 2,372,039.04 | PASS |
| O&M | 1 % × total / year | 23,720.39 | 23,720.39 | PASS |
| Annual saving | 26,207.68 Tk/month × 12 | 314,492.16 | 314,492.16 | PASS |
| Simple payback | total ÷ (saving − O&M) | 8.16 years | 8.16 years | PASS |

Same price on every customer document: core quotation, Studio customer quotation ("Final Proposed Price ৳2,372,039" for 20.15 kWp / 20 kW / 20.48 kWh), Document Pack. Data validator: 0 blocking issues, 1 warning (ENG-TABLE, see 8.4). Master snapshot after "Apply": only `MS-STRUCTURE-SPARE` (one spare position in the 16 × 2 structure grid for 31 modules) — warning.

### 8.3 New commercial defect found and fixed — RC2-C01 (MAJOR)

The Studio customer quotation reused the core grand total whenever the PV kWp alone matched. A Studio design with the same 20.15 kWp but a 15 kW inverter, or a 10.24 kWh battery, printed "Final Proposed Price ৳2,372,039" — a price for equipment it does not quote. Source: unchanged since the Mother File (static check of R7 and the Mother File, one occurrence each).
Fix: the core price is reused only when kWp, inverter kW and battery kWh all match; otherwise "Price: to be confirmed".
Test (`t_audit.js` C01): inverter changed → "to be confirmed" · battery changed → "to be confirmed" · all three equal → ৳2,372,039 · PASS.

### 8.4 Engineering cross-check of the printed schedule (Nilphamari)

| # | Check | Hand calculation | App | Result |
|---|---|---|---|---|
| V18 | String plan, 31 modules, Settings max DC 600 V, Voc,cold 52.59 V | ⌊600 ÷ 52.59⌋ = 11 → 11 + 10 + 10, 578 V | same | PASS against the Settings limit. The real inverter limit is unknown (B-02) |
| V19 | PV DC cable, 3 strings × 2 × 20 m route = 120 m, 4 mm², I = 14 A (Settings Isc) | R = 0.0225 × 40 ÷ 4 = 0.225 Ω per string; ΔV = 3.15 V = 0.7 %; loss 3 × 14² × 0.225 = 132 W | 0.7 %, 132 W | PASS (Isc unverified, B-01) |
| V20 | String fuse (IEC 62548-1: 1.5–2.4 × Isc) | 21.0–33.6 A → 25 A gPV | 25 A | PASS; must also be ≤ module maximum series fuse (B-01) |
| V21 | AC current, 20 kW, 3-phase 400 V | 20,000 ÷ (√3 × 400) = 28.87 A | 28.9 A | PASS |
| V22 | AC cable 10 mm², 25 m | ΔV = √3 × 28.87 × 0.0563 = 2.81 V = 0.7 %; loss 141 W | 0.7 %, 141 W | PASS |
| V23 | AC breaker / ATS | ≥ 1.25 × 28.87 = 36.1 A → 40 A 4P | 40 A 4P | PASS |
| V24 | Battery energy, critical 3.907 kW (50 % of 7.814 kW peak), 4 h, DoD 90 %, η 95 % | 18.28 kWh → 4 × 5.12 = 20.48 kWh; usable 17.51 kWh; 4.48 h | same | PASS |
| V25 | Battery power vs critical load | 4 × 2.56 kW (Settings) = 10.24 kW ≥ 3.907 kW | 10.24 kW | PASS on Settings values; BMS data unverified (B-03) |
| V26 | Battery DC breaker and cable | 20 kW ÷ 51.2 V × (1 ÷ η) ≈ 411 A; × 1.25 = 514 A | "Engineer to size: > 400 A DC", 4 × 95 mm² per pole | **REVIEW** — the app correctly refuses to pick a standard breaker. Real current = inverter battery-port maximum current (B-02/B-03). A 20 kW inverter on a 51.2 V bank is a design question; many 20 kW three-phase hybrids use a high-voltage battery. Not decided here (no model) |
| V27 | DC/AC | 20.15 ÷ 20 = 1.01 | 1.01 | PASS |
| V28 | Inverter vs peak load | 20 kW ≥ 7.814 ÷ 0.85 = 9.19 kW | PASS | PASS |
| V29 | Daily PV energy | 20.15 × 4.5 h × 0.75 = 68.0 kWh | 68.0 kWh | PASS (PSH and PR are Settings assumptions, A-04) |
| V30 | Studio auto inverter after RC2-E04, sample loads | max(0.745 ÷ 0.85, 8.45 ÷ 1.30) = 6.5 kW, DC/AC 1.30 | 6.5 kW, not BLOCKED | PASS (B5) |

---

## 9. Datasheet and standards reference register

### 9.1 Standards used by NPT calculations and documents

Edition checked on the publisher's catalogue on 2026-12-03. The clause text of paid standards was not re-read; NPT uses the well-known formulas listed. "Design according to" a standard is not the same as verified compliance or certification.

| Standard | Edition found | Used in NPT for | Status |
|---|---|---|---|
| IEC 62548-1 — PV arrays, design requirements | 2023, ed. 1.0 ([IEC webstore](https://webstore.iec.ch/publication/64171)) | Cold Voc, string sizing, string fuse 1.5–2.4 × Isc | Formula basis. App text says "IEC 62548"; edition label to be added in a later release (R8) |
| IEC 60364-7-712 — LV installations, solar PV | 2017, ed. 2.0 ([IEC webstore](https://webstore.iec.ch/publication/28213)) | PV installation requirements, SPD and earthing notes | Reference |
| IEC 60364-5-52 — wiring systems | 2009, ed. 3.0 ([IEC webstore](https://webstore.iec.ch/publication/1878)); a 2024 edition is listed ([ANSI](https://webstore.ansi.org/standards/iec/iec6036452eden2024)) | ρ Cu 0.0225 Ω·mm²/m (Annex G), grouping factor 0.65 | Values from the 2009 text; **not re-checked against the 2024 edition** |
| IEC 62446-1 — testing, documentation, maintenance | 2016 + AMD1:2018 ([IEC webstore](https://webstore.iec.ch/publication/24057)) | Test & commissioning document | Reference |
| IEC 61215-1 / IEC 61730-1 — module qualification / safety | 2021 / 2023 ([IEC webstore](https://webstore.iec.ch/publication/59803)) | Module certificate field in the datasheet registry | Must be shown on the module datasheet (B-01) |
| IEC 62109-1 / -2 — inverter safety | 2010 ([IEC webstore](https://webstore.iec.ch/publication/6470)) / 2011 | Inverter certificate field | Must be shown on the inverter datasheet (B-02) |
| IEC 62619 — Li secondary cells, industrial, safety | 2022, ed. 2.0 ([IEC webstore](https://webstore.iec.ch/publication/64073)) | Battery certificate field | Must be shown on the battery datasheet (B-03) |
| IEC 62620 — Li secondary cells, industrial, performance | edition not confirmed this session | Battery performance reference | NOT VERIFIED |
| IEC 61643-31 — SPDs for PV | 2018 ([IEC webstore](https://webstore.iec.ch/publication/26931)) | DC Type II SPD line | Reference |
| IEC 62305 series — lightning protection | edition not confirmed this session | Earthing & LPS line | NOT VERIFIED; earthing ≤ 5 Ω target source still open (R8-3) |
| BNBC 2020 Part 6 — structural loads (wind) | 2020 | Structural studio notes | NPT structure output is not a certified structural design |
| SREDA Net Metering Guidelines | 2018 ([ESMAP RISE copy](https://rise.esmap.org/data/files/library/bangladesh/Renewable%20Energy/Bangladesh_NET%20METERING%20GUIDELINES_2018.pdf)); revision reported 2025 ([pv magazine](https://www.pv-magazine.com/2025/09/10/bangladesh-revises-net-metering-rules-to-expand-solar/)) | Net-metering documentation line | NPT text **not checked against the 2025 revision** |

### 9.2 Equipment datasheets for Nilphamari

No brand or model was ever given for this project (owner PDF, CRM record, Studio and core all use generic "650 Wp module", "20 kW hybrid inverter", "5.12 kWh LiFePO4 module"). A datasheet cannot be looked up without a model, and none is invented. The registry (`Solar Design Studio › Equipment Datasheets`) holds no verified entry for this project.

| ID | Equipment | Exact information needed | Checks that stay BLOCKED until then |
|---|---|---|---|
| B-01 | PV module, 650 Wp | Brand and model; Voc, Vmp, Isc, Imp at STC; β(Voc) and β(Pmax) %/°C; maximum system voltage; maximum series fuse rating; length × width × thickness; IEC 61215 / 61730 certificate | Real cold Voc and string length; string fuse ≤ module rating; structure and roof layout geometry (today 1.134 × 2.278 m, a 580 Wp-class footprint) |
| B-02 | Hybrid inverter, 20 kW, 3-phase | Brand and model; maximum DC input voltage; MPPT voltage window; number of MPPTs and strings per MPPT; maximum input current and short-circuit current per MPPT; maximum PV input power (DC); battery voltage range; maximum battery charge/discharge current; IEC 62109 certificate | MPPT fit of 11/10/10 strings; datasheet DC/AC limit (replaces the 1.30/1.50 screening); battery DC breaker and cable (V26) |
| B-03 | Battery, 4 × 5.12 kWh LiFePO4 | Brand and model; nominal voltage; usable capacity and DoD; BMS maximum continuous charge/discharge current; parallel limit; cycle life at DoD; IEC 62619 certificate | Battery power check (V25) with real BMS values; battery breaker/cable (V26); warranty and life claims |
| B-04 | Site | Measured roof dimensions, obstructions, setbacks; structure type (RCC or tin shed) | Final 2D layout and structure acceptance |

---

## 10. Assumptions, limitations and BLOCKED items

### 10.1 Engineering assumptions in use (labelled, replaceable)

| ID | Assumption | Value | Where | Replaced by |
|---|---|---|---|---|
| A-01 | DC/AC screening limits | review > 1.30, block > 1.50 | Master Snapshot, Studio warnings | Inverter "Maximum PV input power (DC)" when entered |
| A-02 | Studio auto inverter (RC2-E04) | max(peak ÷ 0.85, kWp ÷ 1.30) | Engineering Studio | Manual inverter override or chosen model |
| A-03 | Module electrical defaults | Voc, β(Voc), Isc from Settings (Isc ≈ 14 A implied by the fuse range) | Core string plan, fuse, DC cable | Module datasheet (B-01) |
| A-04 | Solar resource and losses | PSH 4.5 h, PR 0.75 | Core energy and savings | Site-specific irradiance data |
| A-05 | Site minimum temperature | Settings Tmin | Cold Voc | Local climate data |
| A-06 | Inverter max DC voltage | 600 V (Settings) | String plan | Inverter datasheet (B-02) |
| A-07 | Battery module | 5.12 kWh, 2.56 kW per module (Settings) | Battery count and power | Battery datasheet (B-03) |
| A-08 | Critical load share | 50 % of coincident peak, 4 h backup | Core battery sizing | Owner/customer essential-load list |
| A-09 | Cable resistivity and grouping | ρ 0.0225 Ω·mm²/m, factor 0.65 | Cable schedule | — (standard values, 2009 edition) |
| A-10 | Commercial rates, contingency 5 %, markup 12 %, VAT 0 % | Settings | BOQ and quotation | Company price list and the applicable tax rate |
| A-11 | Earthing target ≤ 5 Ω | — | Earthing line | Source to be confirmed (R8-3) |

### 10.2 Limitations
- NPT output is preliminary engineering. It is not a certified electrical or structural design and carries no regulatory approval.
- Local browser storage only; no cloud sync or multi-user backend in this release.
- Firefox, Safari and Edge not tested; real printer output not tested.
- The datasheet DC/AC path (`pdcMax` entered) has no runtime test with a real datasheet.
- In-app release string still reads 26.9.2 (build label V26.9.3-RC2 is in the build manifest).

### 10.3 BLOCKED
| Item | Blocked by |
|---|---|
| Nilphamari engineering acceptance (MPPT fit, real string length, battery port current, structure geometry) | B-01, B-02, B-03 (no equipment models) |
| Production approval | Owner decision, after B-01…B-03 and a Firefox/Safari check |

---

## 11. Release manifest and SHA-256
See `SHA256SUMS.txt` and `RELEASE_MANIFEST.json`. Build: `python3 build/build.py NPT_V26_9_2.html build/spec_rc2.json NPT_V26_9_3_RC2.html V26.9.3-RC2` (reproducible; only the build timestamp in the embedded manifest changes). Segment integrity: 459 segments, 52 modules, 0 mismatches (in-app rebuild 0).

## 12. Backup, restore and rollback
- **Before switching:** in the current app, Administration › Backup › complete backup (JSON) — includes CRM, projects, datasheets, Recycle Bin.
- **Install RC2:** open `NPT_V26_9_3_RC2.html` in the same browser profile and folder origin as before; existing local data is read as-is (no migration; one new key `npt_master_snapshot_v1`).
- **Rollback:** open `rollback/NPT_V26_9_2_REHAB_R7_ROLLBACK.html`. R7 ignores `npt_master_snapshot_v1` and the optional datasheet field `pdcMax`; all other data is shared and unchanged. If anything looks wrong, restore the JSON backup taken above.
- **Verify a file:** `sha256sum -c SHA256SUMS.txt`.
