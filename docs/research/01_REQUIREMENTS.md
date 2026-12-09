# 01 — Requirements Specification

Each requirement is explicitly tagged per project rules:
- **CONFIRMED:** Derived from explicit user requirements or verified optical/engineering standards.
- **PROPOSED:** Researched engineering recommendation awaiting user approval.
- **UNRESOLVED:** Missing decision or open alternative requiring user selection.

---

## 1. Scope & Domain Boundaries

| ID | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| **REQ-SCP-01** | Support **conventional single-vision (SV)** prescription lenses (spherical and sphero-cylindrical) in Phase 1. | **CONFIRMED** | Excludes progressives (PALs), bifocals, trifocals, and prism-ground prescriptions initially. |
| **REQ-SCP-02** | Support individual **loose lenses** as the primary inventory unit (per-eye matching for OD and OS independently). | **CONFIRMED** | Paired donor lenses may share a `donor_pair_id` for bundled lookup without forcing paired purchase. |
| **REQ-SCP-03** | Support **surplus / cancelled-order uncut or edged SV stock** alongside used consumer lenses. | **PROPOSED** | Improves supply quality, lowers verification risk, and increases high-index/specialty availability. |
| **REQ-SCP-04** | Support **complete used spectacles** (as an intact pair or split into frame + 2 loose lenses). | **UNRESOLVED** | Needs user decision; see [HANDOFF.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/HANDOFF.md). |
| **REQ-SCP-05** | Exclude glass (mineral) lenses in jurisdictions requiring individual drop-ball testing (`21 CFR 801.410`) unless lab-certified. | **PROPOSED** | Used glass lenses carry unknown micro-fracture history and require individual impact re-testing per US law. |

---

## 2. Functional Requirements — Seller & Inventory Intake

| ID | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| **REQ-SEL-01** | Capture lens optical data: Sphere (`SPH`), Cylinder (`CYL`), Axis (`AXIS`), cylinder notation (`+`/`-`), refractive index/material (if known), coatings (AR, photochromic, polarized, tint), and verification source. | **CONFIRMED** | Automatically normalize internally to minus-cylinder and Thibos power vector `(M, J0, J45)` while preserving original notation. |
| **REQ-SEL-02** | Capture physical geometry of the loose lens: maximum width, height, edge type (`V-bevel`, `semi-rimless groove`, `rimless/drilled`, `flat/uncut`), approximate edge thickness, and optical center (`OC`) coordinates relative to lens silhouette. | **CONFIRMED** | Without `OC` position and `Axis` reference orientation on the lens contour, accurate astigmatic/centration fitting is impossible. |
| **REQ-SEL-03** | Capture standardized calibration photos of each lens on a downloadable/printable **ArUco / checkerboard calibration mat** (or ISO-7810 credit-card scale reference) plus angled surface-reflection photos for defect screening. | **PROPOSED** | Enables sub-millimeter planar homography rectification to extract a 2D lens polygon (`TRCFMT`-compatible) without specialized hardware. |
| **REQ-SEL-04** | Accept `.oma` / `.vca` (VCA DCS v3.14) trace files directly from optician/lab sellers or partner tracers. | **PROPOSED** | Industry-standard 360/400/1000-point radial representation; eliminates photo-measurement error when available. |
| **REQ-SEL-05** | Enforce explicit **Verification State** on every listing (`UNVERIFIED_SELF_REPORTED`, `PRE_SCREENED_RX_CARD`, `LAB_VERIFIED_FOCIMETRY`, `REJECTED`). | **CONFIRMED** | Unverified listings must never be displayed or marketed as verified. |

---

## 3. Functional Requirements — Buyer & Prescription Input

| ID | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| **REQ-BUY-01** | Capture buyer prescription: OD & OS `SPH`, `CYL`, `AXIS`, prescription date, and prescriber jurisdiction/expiry status. | **CONFIRMED** | Validate format (`0.25 D` steps standard, `0.01 D` digital Rx optional, axis `1–180°`). |
| **REQ-BUY-02** | Capture **monocular PD** (`PD_R`, `PD_L`) or binocular PD (with clear accuracy warning when only binocular PD is supplied), plus optional fitting height (`OCHT`) and existing frame parameters (`A`, `B`, `DBL`, `ED`, rim type). | **CONFIRMED** | High powers (`>|3.00| D`) require monocular PD to prevent horizontal prism imbalance exceeding ANSI/ISO limits. |
| **REQ-BUY-03** | Allow buyers to upload their **own frame** dimensions/trace (for "find lenses that fit my frame") OR browse the **recommended frame catalog** (for "find lenses + compatible frame"). | **PROPOSED** | Supports both core user journeys: (a) lens-first -> frame recommendation, and (b) Rx+frame -> lens search. |
| **REQ-BUY-04** | Check prescription expiration / regulatory compliance before finalizing purchase where legally required. | **UNRESOLVED** | Depends on target deployment jurisdiction (e.g., US state Rx rules vs EU/other regions). |

---

## 4. Functional Requirements — Optical & Geometric Matching Engine

| ID | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| **REQ-MAT-01** | Perform deterministic **optical compatibility evaluation** using a selectable regional tolerance profile (`ANSI_Z80_1_2025`, `ISO_21987_2017`, or `STRICT_INTERSECTION`), accounting for verification measurement uncertainty. | **CONFIRMED** | Must evaluate OD and OS both individually (sphere, cylinder, axis) and **binocularly** (vertical and horizontal prism imbalance at buyer's PD). |
| **REQ-MAT-02** | Perform deterministic **geometric compatibility evaluation** in two distinct modes: **Direct-Fit** (drop-in without cutting) and **Re-Edge Fit** (target frame polygon fits strictly inside lens silhouette with kerf/bevel margin under valid rotation & OC alignment). | **CONFIRMED** | Must account for `ED`, `A`, `B`, `DBL`, `OC` offset, allowed axis rotation window, edge bevel compatibility, and base curve compatibility (`|BC_lens - BC_frame| <= 1.0 D` guideline). |
| **REQ-MAT-03** | Enforce **edge-type transition rules** (e.g., reject re-edging a thin/drilled rimless lens into a full-rim groove if thickness/holes conflict; flag drill-mount holes inside target perimeter as disqualifying). | **PROPOSED** | Prevents structural lens fracture and mounting failures at the optical lab. |
| **REQ-MAT-04** | Produce **structured explainable match reports** detailing every pass/fail check, numeric margin (e.g., `Sphere Δ = +0.00 D`, `Axis margin = 2.0° / ±3.0°`, `Min edge clearance = +2.4 mm`, `Induced vertical prism = 0.12 Δ / 0.33 Δ limit`), and required lab action (`Direct Mount` vs `Re-Edge +1.5 mm margin`). | **CONFIRMED** | Directly fulfills prompt requirement #7 (no opaque "% match"). |
| **REQ-MAT-05** | Provide a **Total Landed Cost vs. New Lens Benchmark** estimate alongside matches so buyers do not overpay for re-edged basic lenses. | **PROPOSED** | Protects user trust by transparently showing when new stock lenses are cheaper than used+re-edging. |

---

## 5. Functional Requirements — Frame Recommendation & Catalog

| ID | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| **REQ-FRM-01** | Maintain a frame catalog storing `A`, `B`, `DBL`, `ED`, rim construction (`full_rim_acetate`, `full_rim_metal`, `semi_rimless_nylon`, `rimless_drill`), frame base curve (`FCRV`), and ideally a full 2D contour (`.oma`/`.vca` or normalized polygon). | **CONFIRMED** | Parametric box `(A, B, DBL, ED)` alone is insufficient for odd shapes (aviator, cat-eye, geometric); full 2D contours are needed for guaranteed cut-out. |
| **REQ-FRM-02** | Recommend frames ranked by: (1) geometric fit feasibility (direct-fit vs re-edge margin), (2) optical/cosmetic edge thickness & base curve match, and (3) buyer facial width / bridge / temple size preferences. | **PROPOSED** | Prevents recommending frames that fit the lens geometrically but do not fit the buyer's face. |
| **REQ-FRM-03** | Source initial frame traces from open/partner catalogs, optician trace uploads, or licensed catalog APIs (e.g., FramesData) with clear distinction between **Exact Traced Contour** vs **Parametric Box Estimate**. | **PROPOSED** | Parametric estimates must carry a safety flag requiring trace verification before edging. |

---

## 6. Safety, Verification & Quality Control Requirements

| ID | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| **REQ-SAF-01** | **Hard Verification Gate:** No used lens may be dispensed to a buyer without passing physical verification on an **ISO 8598-1 compliant focimeter** (back vertex power, cylinder, axis, optical center marking, unwanted prism) and physical surface inspection (cracks, chips, AR crazing, delamination, central-zone scratches). | **CONFIRMED** | Automated CV/smartphone checks are strictly preliminary triage (`PRE_SCREENED`), never final safety authorization. |
| **REQ-SAF-02** | **Mounted Final Verification Gate:** After mounting or re-edging into the frame, the completed spectacles must be verified against **ISO 21987:2017 / ANSI Z80.1-2025** for mounted back vertex power, axis, and **binocular prism imbalance** at the buyer's PD. | **CONFIRMED** | Optical center shift during re-edging can introduce unacceptable vertical or horizontal prism imbalance. |
| **REQ-SAF-03** | Track full **Chain-of-Custody & Audit Log** (unverified listing -> intake photo -> lab focimetry log + inspector ID + timestamp -> edging job -> final mounted verification pass/fail). | **PROPOSED** | Required for liability traceability, recall handling, and dispute resolution. |
| **REQ-SAF-04** | Enforce **Zone-Based Optical Defect Rules**: zero tolerance for cracks, edge chips propagating into bevel, or coating crazing/delamination in the central `20–30 mm` optical zone. | **PROPOSED** | Prevents dispensing unsafe or visually degraded lenses. |

---

## 7. Non-Functional & Engineering Requirements

| ID | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| **REQ-NFR-01** | Deterministic, reproducible matching: identical inputs must always yield identical match statuses and numeric margins, versioned by `tolerance_standard_version`. | **CONFIRMED** | Essential for auditability and regression testing. |
| **REQ-NFR-02** | Geometric matching latency `< 500 ms` per buyer Rx query against up to `10,000` active loose lenses using spatial/dioptric pre-filtering (index by power vector / sphere / cylinder buckets before polygon nesting). | **PROPOSED** | Achievable with SQL/vector indexing + fast 2D bounding-box / ED pre-filters before Shapely/Clipper2 polygon containment. |
| **REQ-NFR-03** | Health & prescription data protection: encrypt Rx records at rest and in transit, minimize PII retention, and isolate medical/Rx metadata from public marketplace listings. | **CONFIRMED** | Prescription data is protected health information (PHI/special category data) in several jurisdictions (HIPAA/GDPR considerations). |
| **REQ-NFR-04** | Explicit uncertainty propagation: never round or silently coerce measurements without recording original precision and tolerance margin. | **CONFIRMED** | Per prompt Section 10 rules. |
