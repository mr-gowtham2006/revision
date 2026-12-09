# HANDOFF — REV PROJ Phase A Status & Decision Gate

**Project:** REV PROJ (Used Prescription Lens & Compatible Frame Matching Platform)  
**Directory:** `C:\Users\Admin\.gemini\antigravity\scratch\REV-PROJ`  
**Phase Completed:** Phase A — Independent Research, Feasibility Analysis & Implementation Planning  
**Code Implementation Status:** **Not started** (greenfield workspace; awaiting user review and Phase 0 approvals).

---

## 1. Confirmed Requirements (`CONFIRMED`)
- **REQ-SCP-01 / 02:** Phase 1 targets **conventional Single-Vision (SV)** lenses only (spherical & sphero-cylindrical); excludes progressives, bifocals, trifocals, and prism-ground lenses. Primary supply unit is individual **loose lenses** (decoupled OD and OS).
- **REQ-MAT-01 / 02 / 04:** Deterministic optical (`ANSI Z80.1-2025` / `ISO 21987:2017`) and geometric (`ISO 8624:2020`, `Shapely`/`Clipper2` polygon nesting) matching with **explainable pass/fail/margin reports**—no opaque match percentages.
- **REQ-SAF-01 / 02:** **Mandatory Professional Verification Gate** (`ISO 8598-1` focimetry + physical surface inspection + mounted final verification). Smartphone/CV tools are strictly intake triage and never authorize optical safety.
- **REQ-NFR-03:** Strict protection and isolation of buyer prescription/health data.

---

## 2. Key Proposed Engineering Decisions (`PROPOSED` — Awaiting Approval)
1. **Economic Target Niche:** Prioritize **direct-fit (drop-in)** matches, **high-value specialty SV lenses** (high-index `1.67/1.74`, polarized Rx, photochromic, high Rx), and **cancelled-order/surplus SV inventory**, while showing a transparent cost benchmark against new stock lenses (`$3–$7.10/pair` wholesale).
2. **Two-Tier Intake Geometry:** Support industry-standard **`.oma`/`.vca` (`DCS v3.14`) traces** (`δ = 1.0 mm` margin) for lab/optician listings, and a **printable ArUco Calibration Mat + OpenCV homography** (`δ = 2.0 mm` safety margin) for consumer listings.
3. **Power-Vector & Matrix Matching + Guard-Banding:** Use Thibos `(M, J0, J45)` indexing, `2×2` dioptric matrix Prentice prism calculation, and guard-banded tolerances reserving margin for focimeter repeatability and edging rotation error.
4. **Technology Stack:** `Python 3.12 + FastAPI + NumPy + Shapely + pyclipper + OpenCV` backend, `PostgreSQL 16` database, `Redis/ARQ` CV queue, `S3`-compatible storage, and `Next.js + TypeScript` frontend with interactive SVG 2D fit visualizer.
5. **Material & Design Safety Exclusions:** Exclude **mineral glass lenses** (due to `21 CFR 801.410` individual post-edging drop-ball testing and unknown micro-fractures) and lock rotation (`no 180° flip`) on `FREEFORM_SV` / engraved lenses.
6. **Starter Frame Catalog:** Launch with a curated `50–200` traced starter catalog + buyer BYOF photo tracing, abstracting the catalog provider so commercial `FramesData` API can plug in later without refactoring.

---

## 3. Unresolved Decisions Required From User (`UNRESOLVED`)
1. **Complete Used Spectacles Policy:** Should Phase 1 strictly exclude complete spectacles, allow them only if split into `frame + 2 loose lenses`, or also support intact direct-wear pair matching?
2. **Primary Target Jurisdiction:** Which optical standard and regulatory framework governs initial launch (`US: ANSI Z80.1-2025 + FDA 21 CFR 801.410 + state Rx rules` vs. `EU/International: ISO 21987:2017` vs. configurable multi-region)?
3. **Fulfillment & Lab Verification Topology:** Will verification run through a **single centralized partner optical lab/hub** (simplest QC & inventory seeding) or a **distributed network of local partner opticians**?
4. **Supply Seeding Strategy:** Approve including **partner lab surplus / cancelled-order SV lenses** alongside consumer used lenses to solve cold-start inventory sparsity?
5. **Initial Frame Catalog Approach:** Approve starting with a **curated traced frame library + BYOF photo trace** for MVP before licensing `FramesData`?

---

## 4. Document Index

- [00_PROJECT_OVERVIEW.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/00_PROJECT_OVERVIEW.md)
- [01_REQUIREMENTS.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/01_REQUIREMENTS.md)
- [02_EXISTING_SOLUTIONS.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/02_EXISTING_SOLUTIONS.md)
- [03_TECHNICAL_RESEARCH.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/03_TECHNICAL_RESEARCH.md)
- [04_PROBLEM_AND_SOLUTION_REGISTER.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/04_PROBLEM_AND_SOLUTION_REGISTER.md)
- [05_FEATURE_PROPOSALS.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/05_FEATURE_PROPOSALS.md)
- [06_APPROACH_COMPARISON.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/06_APPROACH_COMPARISON.md)
- [07_SYSTEM_ARCHITECTURE.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/07_SYSTEM_ARCHITECTURE.md)
- [08_OPTICAL_AND_GEOMETRIC_SPECIFICATIONS.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/08_OPTICAL_AND_GEOMETRIC_SPECIFICATIONS.md)
- [09_IMPLEMENTATION_ROADMAP.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/09_IMPLEMENTATION_ROADMAP.md)
- [10_TESTING_AND_VALIDATION.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/10_TESTING_AND_VALIDATION.md)
- [11_RISK_AND_UNCERTAINTY_REGISTER.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/11_RISK_AND_UNCERTAINTY_REGISTER.md)
- [SOURCES.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/SOURCES.md)
- [HANDOFF.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/HANDOFF.md)

---

## 5. Recommended Next Steps
1. User reviews Phase A findings and resolves the 5 decisions in Section 3.
2. Lock Phase 0 specification & confirm approval of Tier 1 MVP features (`05_FEATURE_PROPOSALS.md`).
3. Authorize Phase 1 implementation: build and validate the `rev_optics` Python optical & geometric engine first (`09_IMPLEMENTATION_ROADMAP.md`).
