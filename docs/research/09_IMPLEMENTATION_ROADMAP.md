# 09 — Phased Implementation Roadmap

This roadmap is sequenced strictly by engineering dependencies. Phase 0 resolves open product/safety decisions; Phases 1–2 build and validate the deterministic mathematical core before any UI/marketplace plumbing is wired up.

```mermaid
flowchart LR
    P0["Phase 0: Decisions & Spec Freeze"] --> P1["Phase 1: Optical & Geometric Core"]
    P1 --> P2["Phase 2: Data Model, VCA Parser & Frame Catalog"]
    P2 --> P3["Phase 3: CV Photo Intake & Pre-Screener"]
    P2 --> P4["Phase 4: Matching & Frame Recommendation API"]
    P3 --> P5["Phase 5: Lab QC Verification Portal & State Machine"]
    P4 --> P5
    P5 --> P6["Phase 6: Buyer/Seller Web App & Visualizer"]
    P6 --> P7["Phase 7: Clinical/Physical Validation & Pilot Launch"]
```

---

## Phase 0: Spec Freeze & Unresolved Decision Resolution
1. **Objective:** Resolve open business/scope/regulatory decisions before writing application code.
2. **Components:** Decision log sign-off (complete-glasses policy, target launch jurisdiction, partner lab pilot model, pricing benchmark source).
3. **Technical Approach:** Review [HANDOFF.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/HANDOFF.md) decisions with stakeholder.
4. **Dependencies:** Phase A research (complete).
5. **Algorithms:** None.
6. **Inputs/Outputs:** Inputs = Phase A docs; Outputs = Locked `v1.0` PRD & compliance checklist.
7. **Steps:** (1) Review unresolved questions; (2) Confirm launch geography (`ANSI Z80.1-2025` vs `ISO 21987:2017`); (3) Confirm partner lab intake workflow.
8. **Acceptance Criteria:** Zero `UNRESOLVED` blockers on MVP schema/workflow.
9. **Potential Problems & Solutions:** *Scope creep into progressives* -> explicitly lock `SV_ONLY` feature flag.
10. **Completion Condition:** Stakeholder sign-off on Phase 0 decisions.

---

## Phase 1: Deterministic Optical & Geometric Engine (`rev_optics`)
1. **Objective:** Build and unit-test the standalone Python optical/geometric library independent of web frameworks or DBs.
2. **Components:** Rx parser/normalizer, power-vector & 2×2 matrix module, `ANSI Z80.1-2025` / `ISO 21987:2017` tolerance evaluator, Prentice prism imbalance calculator, `Shapely`/`pyclipper` polygon containment & rotation solver, bevel/base-curve rules, explainability formatter.
3. **Technical Approach:** Pure Python 3.12 + `NumPy` + `Shapely 2.x` + `pyclipper`.
4. **Dependencies:** Phase 0 (standard selection).
5. **Algorithms:** Minus-cyl transposition; Thibos `(M, J0, J45)`; Keating `F` matrix; inward Minkowski/Clipper offset; bounded-angle polygon `covers()` optimization.
6. **Inputs/Outputs:** Inputs = Normalized Rx dicts + 2D polygons; Outputs = `MatchResult(compatible, mode, rotation_deg, oc_shift_mm, min_clearance_mm, prism_imbalance, margin_report[])`.
7. **Steps:** (1) Implement Rx & power-vector math; (2) Implement ANSI/ISO tolerance tables + guard-banding; (3) Implement polygon containment + rotation search; (4) Implement binocular prism imbalance solver; (5) Implement structured explanation generator.
8. **Acceptance Criteria:** 100% pass on >=100 deterministic optical/geometric oracle test cases (including edge cases: `180°/1°` axis wrap, oblique cylinder prism, drill-hole masking, asymmetric OC).
9. **Potential Problems & Solutions:** *Clipper integer scaling precision loss* -> scale mm coordinates by `1000` (`µm` integers) before `pyclipper` operations.
10. **Completion Condition:** `rev_optics` packaged with `pytest` suite >=95% branch coverage.

---

## Phase 2: Database Schema, VCA/OMA Parser & Starter Frame Catalog
1. **Objective:** Establish PostgreSQL persistence, VCA/OMA trace ingestion, and an initial traced frame catalog.
2. **Components:** SQLAlchemy/Alembic schema, `.oma`/`.vca` DCS v3.14 parser/exporter, parametric frame envelope fallback, bulk partner-lab CSV+OMA importer, economic benchmark calculator.
3. **Technical Approach:** PostgreSQL 16 + FastAPI repository layer; port MIT-licensed VCA parsing rules (`TRCFMT`, `R=`, `DBL`, `FCRV`) cleanly to Python.
4. **Dependencies:** Phase 1 (`rev_optics` geometry models).
5. **Algorithms:** Polar-to-Cartesian trace decoding (`R` in `0.01 mm`), right/left eye nasal mirroring, `ED` calculation (twice max radius from boxed center).
6. **Inputs/Outputs:** Inputs = `.oma`/`.vca` text files, frame metadata CSVs; Outputs = Persisted `frame_models`, `frame_traces`, and `lens_items`.
7. **Steps:** (1) Create Alembic migrations; (2) Build & test `.oma` parser against real/synthetic DCS v3.14 traces; (3) Seed 50–100 starter frame traces + parametric shapes; (4) Build bulk lab inventory import CLI/endpoint.
8. **Acceptance Criteria:** Round-trip VCA parse->polygon->VCA export preserves `A`, `B`, `ED` within `±0.05 mm`.
9. **Potential Problems & Solutions:** *Proprietary `.job`/`.ptn` files from some edgers* -> explicitly require VCA ASCII export (`DCS v3.14`) and reject unparsed binary formats with clear errors.
10. **Completion Condition:** Seeded catalog queryable via repository tests.

---

## Phase 3: CV Calibrated Photo Intake & Pre-Screening Worker *(Can run in parallel with Phase 4)*
1. **Objective:** Allow consumer sellers and BYOF buyers to capture scaled 2D lens contours from smartphone photos.
2. **Components:** Printable ArUco calibration mat PDF generator, OpenCV homography rectification worker, lens contour segmentation + overlay SVG, basic blur/glare/gross-defect quality gate.
3. **Technical Approach:** `opencv-contrib-python` (`cv2.aruco`, `findHomography`, Canny/GrabCut/adaptive thresholding) running in Redis/ARQ worker.
4. **Dependencies:** Phase 2 (S3/storage & lens intake schema).
5. **Algorithms:** 4-marker planar homography rectification, camera tilt angle check, contour smoothing (Douglas-Peucker `0.1 mm`), Laplacian variance blur check, specular glare area ratio.
6. **Inputs/Outputs:** Inputs = Raw JPEG/PNG photo of lens on mat; Outputs = Rectified contour polygon + confidence flag + visual check SVG.
7. **Steps:** (1) Generate A4/Letter calibration mat PDF with dark contrasting lens pad; (2) Implement ArUco detection & homography; (3) Implement contour extractor + manual corner-nudge output; (4) Add blur/glare rejection gate.
8. **Acceptance Criteria:** Measured dimensions `(A, B, ED)` within `±1.0 mm` of caliper/tracer ground truth on test set of `>=20` lenses under varied smartphone cameras.
9. **Potential Problems & Solutions:** *Transparent rimless lens blending into background* -> enforce dark matte center zone on printable mat + oblique light instruction.
10. **Completion Condition:** End-to-end photo upload -> rectified polygon stored in DB with `geometry_source = ARUCO_PHOTO`.

---

## Phase 4: Matching & Frame Recommendation API
1. **Objective:** Expose high-speed, explainable lens-matching and frame-recommendation endpoints.
2. **Components:** Dioptric & ED SQL pre-filter, `rev_optics` candidate evaluator, binocular pair assembler (combining best OD + OS + shared frame), frame ranker, economic value indicator.
3. **Technical Approach:** FastAPI REST endpoints; two-stage pipeline (SQL index filter on `(M ± tol, |C| ± tol)` -> Python `rev_optics` verification -> binocular prism check).
4. **Dependencies:** Phase 1 + Phase 2.
5. **Algorithms:** Power-vector range query; multi-eye frame intersection (`frame F` must fit *both* matched `OD` and `OS` lenses simultaneously!).
6. **Inputs/Outputs:** Inputs = Buyer Rx + Monocular PD + Preferences; Outputs = Ranked `(OD_lens, OS_lens, Frame, MatchReport, CostComparison)` bundles.
7. **Steps:** (1) Implement single-eye & frame-filter API; (2) Implement binocular pair+frame intersection solver; (3) Add cost-vs-new benchmark badge; (4) Add Rx watchlist alert hook.
8. **Acceptance Criteria:** Query latency `< 500 ms` across `10,000` synthetic lenses; 100% deterministic ordering and accurate `UNVERIFIED` vs `LAB_VERIFIED` flags.
9. **Potential Problems & Solutions:** *Combinatorial blowup pairing OD × OS × Frames* -> evaluate top-K lenses per eye independently per candidate frame, then check binocular prism only on passing `(OD, OS)` pairs.
10. **Completion Condition:** API integration tests passing with benchmarked latency `< 500 ms`.

---

## Phase 5: Partner Lab QC Verification Portal & Order State Machine
1. **Objective:** Enforce the mandatory professional focimetry gate, physical defect inspection, and mounted final verification.
2. **Components:** RBAC auth, transactional reservation locking (`qty = 1`), Lab Intake Focimetry form (records `ISO 8598-1` readings, `OC`, `180°`, base curve, thickness, defect grading), re-match re-verification trigger if lab readings differ from seller estimates, Final Mounted Verification form (`ISO 21987` / `ANSI Z80.1`).
3. **Technical Approach:** FastAPI strict state-transition service + append-only `lab_verifications` audit log.
4. **Dependencies:** Phase 3 + Phase 4.
5. **Algorithms:** Automatic post-QC re-run of `rev_optics` using *actual measured* `(SPH, CYL, AXIS, OC, BC)` against buyer Rx before authorizing edging/mounting.
6. **Inputs/Outputs:** Inputs = Focimeter & caliper/lens-clock readings; Outputs = Signed `LAB_VERIFIED` / `REJECTED` state + `.oma` edging job packet.
7. **Steps:** (1) Implement RBAC + reservation locks; (2) Build Lab Intake QC endpoint with automatic re-match check; (3) Build Final Mounted QC endpoint; (4) Add buyer refund/re-match fallback if intake QC rejects a lens.
8. **Acceptance Criteria:** Zero state bypasses possible via API/DB tests; automatic order hold if lab focimetry deviates past tolerance.
9. **Potential Problems & Solutions:** *Intake focimetry reveals unexpected OC offset breaking frame fit* -> automatically trigger re-query for compatible alternative frames or buyer approval/refund.
10. **Completion Condition:** Complete chain-of-custody lifecycle verified by end-to-end tests.

---

## Phase 6: Buyer, Seller & Lab Web Applications + 2D Visualizer
1. **Objective:** Build clean, usable interfaces for sellers, buyers, and partner optical labs.
2. **Components:** Next.js frontend: Seller guided mat-photo flow + contour confirmation slider; Buyer Rx form + explainable match cards + interactive SVG 2D overlay (`lens silhouette + frame outline + OC + rotation`); Lab QC dashboard.
3. **Technical Approach:** Next.js App Router + TypeScript + SVG geometry viewer.
4. **Dependencies:** Phase 3, Phase 4, Phase 5.
5. **Algorithms:** Client-side SVG transform rendering `(tx, ty, theta)` returned by `rev_optics`.
6. **Inputs/Outputs:** User actions -> FastAPI endpoints -> Visual explainable match UI.
7. **Steps:** (1) Auth & Buyer Rx / Search UI; (2) Interactive 2D Match & Clearance Visualizer; (3) Seller ArUco Intake UI; (4) Partner Lab QC UI.
8. **Acceptance Criteria:** Usability walkthrough across all 3 personas; unverified lenses visually distinct and locked from direct-wear claims.
9. **Potential Problems & Solutions:** *Buyer confused by optical jargon* -> pair exact numeric margins with plain-language tooltips ("+2.0 mm safe trimming margin around your frame").
10. **Completion Condition:** Full staging deployment passing E2E Playwright tests.

---

## Phase 7: Physical Bench Validation & Controlled Pilot
1. **Objective:** Validate software predictions against real physical lenses, optical tracers, focimeters, and an edger before public launch.
2. **Components:** Physical test bench (`20–30` real used SV lenses across CR-39, poly, high-index), partner lab blind verification, pilot launch with partner-supplied surplus/cancelled lenses.
3. **Technical Approach:** Compare software `ArUco` vs `.oma` traces, compare `rev_optics` pass/fail vs licensed optician judgment, edge `10` test pairs and verify mounted result on `ISO 8598-1` focimeter.
4. **Dependencies:** Phase 6.
5. **Steps:** (1) Collect 20–30 diverse sample lenses; (2) Run intake -> match -> edging -> final mounted QC; (3) Measure failure/rejection modes; (4) Tune safety buffers (`δ_photo`, guard bands) from empirical error distribution.
6. **Acceptance Criteria:** `100%` of software-approved physical test mounts pass final `ISO 21987` / `ANSI Z80.1` focimetry and physical fit without cut-out or crazing.
7. **Completion Condition:** Signed physical validation report -> Go/No-Go for production pilot.
