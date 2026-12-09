# 07 — Recommended System Architecture

This architecture is designed around **correctness, explainability, deterministic matching, and a hard verification safety boundary**, using open-source, low-cost infrastructure suitable for real-world deployment.

---

## 1. Architectural Principles

1. **Deterministic Optical & Geometric Core:** All prescription matching, tolerance evaluation, power-vector math, and 2D polygon nesting live in a pure, stateless, versioned Python domain library (`rev_optics`) with zero ML nondeterminism.
2. **Hard Safety Boundary in State Machine:** A lens's `verification_status` and `geometry_confidence` strictly gate what actions are permitted (pre-screen display vs binding checkout vs edging dispatch).
3. **Provenance-First Data Model:** Every measurement carries `{value, unit, source, confidence, measured_at, verifier_id}` so estimated data is never conflated with focimeter-measured data.
4. **Decoupled Async Media/CV Pipeline:** Photo rectification (`ArUco`/homography) and image quality/defect pre-screening run asynchronously as background jobs, presenting an interactive contour confirmation overlay to the user before saving.

---

## 2. High-Level System Diagram

```mermaid
flowchart TB
    subgraph Clients["Client Layer (Next.js / TypeScript)"]
        SellerUI["Seller Intake & ArUco Guided Camera"]
        BuyerUI["Buyer Rx Input, Match Explorer & 2D Fit Viewer"]
        LabUI["Partner Optician / Lab QC & Focimetry Portal"]
    end

    subgraph API["API Gateway & Orchestration (FastAPI / Python)"]
        Auth["Auth & RBAC (Buyer / Seller / Partner Lab / Admin)"]
        IntakeAPI["Listing & Rx Intake Service"]
        MatchAPI["Matching & Frame Recommendation API"]
        OrderAPI["Fulfillment & Verification Gate State Machine"]
    end

    subgraph Engines["Core Domain & Processing Engines"]
        OpticsCore["rev_optics: Deterministic Optical & Geometric Engine<br/>(NumPy + Shapely + pyclipper + VCA/OMA Parser)"]
        CVWorker["Async CV Intake Worker<br/>(OpenCV ArUco Homography + Quality/Defect Triage)"]
    end

    subgraph Data["Storage & Indexing Layer"]
        PG["PostgreSQL 16 + PostGIS / JSONB<br/>(Lenses, Frames, Prescriptions, Verifications, Audit Log)"]
        S3["Object Storage (S3-Compatible)<br/>(Intake Photos, .oma Traces, QC Reports)"]
        Redis["Redis Queue & Cache<br/>(CV Jobs, Match Caching, Watchlist Alerts)"]
    end

    Clients --> API
    IntakeAPI --> CVWorker
    MatchAPI --> OpticsCore
    OrderAPI --> OpticsCore
    API --> PG
    API --> S3
    CVWorker --> S3
    CVWorker --> Redis
```

---

## 3. Recommended Technology Stack (Evidence-Based)

| Layer | Technology Choice | Justification |
| :--- | :--- | :--- |
| **Backend & Core Matching Engine** | **Python 3.12 + FastAPI** | Python hosts the strongest deterministic geometry & CV ecosystem (`Shapely 2.x`, `pyclipper`, `NumPy`, `OpenCV`) in a single runtime—avoiding serialization overhead or FFI bugs between a web API and a separate C++/Python geometry engine. |
| **Frontend** | **Next.js (React + TypeScript) + HTML5 SVG/Canvas** | Renders interactive 2D lens-vs-frame nesting overlays (zoom/rotate/clearance visualization) and guided mobile camera capture cleanly in-browser. |
| **Primary Database** | **PostgreSQL 16** (+ `PostGIS` optional) | Relational integrity + ACID transactions for inventory locking (preventing two buyers from claiming the same unique loose lens) + fast B-tree/composite indexes on `(power_m_bucket, cyl_bucket, verification_status)` + JSONB for structured audit logs and `.oma` polygons. |
| **Background Jobs** | **Redis + ARQ / Celery** | Isolates OpenCV photo rectification and watchlist matching alerts from synchronous API latency. |
| **Object Storage** | **S3-compatible (MinIO local / AWS S3 or R2 prod)** | Stores raw intake photos, rectified silhouettes, `.oma` files, and signed Lab QC PDFs/images with strict private ACLs for Rx uploads. |

---

## 4. Core Data Model (Entity Relationship Summary)

```mermaid
erDiagram
    USER ||--o{ LENS_ITEM : lists
    USER ||--o{ BUYER_RX : owns
    LENS_ITEM ||--o{ LAB_VERIFICATION : verified_by
    LENS_ITEM ||--o{ MATCH_CANDIDATE : evaluated_in
    FRAME_MODEL ||--o{ FRAME_TRACE : has
    FRAME_MODEL ||--o{ MATCH_CANDIDATE : recommended_for
    BUYER_RX ||--o{ MATCH_CANDIDATE : generates
    MATCH_CANDIDATE ||--o| ORDER_JOB : converts_to
    ORDER_JOB ||--o{ CUSTODY_EVENT : tracks
```

### Key Tables & Critical Fields

1. **`lens_items`**
   - `id`, `seller_id`, `donor_pair_id` (nullable UUID linking original OD/OS pair), `status` (`DRAFT`, `LISTED_UNVERIFIED`, `RESERVED`, `AT_LAB_QC`, `VERIFIED_AVAILABLE`, `EDGED_MOUNTED`, `REJECTED`)
   - **Optical Fields (normalized minus-cyl):** `sph_d`, `cyl_d`, `axis_deg` (`1..180`), `power_m`, `power_j0`, `power_j45`, `lens_design_type` (`STANDARD_SV`, `ASPHERIC_SV`, `FREEFORM_SV`, `UNKNOWN`), `material` (`CR39`, `POLY`, `TRIVEX`, `HI_160`, `HI_167`, `HI_174`), `coatings[]`, `base_curve_d` (nullable)
   - **Geometric Fields:** `contour_poly_mm` (normalized 2D polygon relative to lens geometric center), `geometry_source` (`OMA_TRACE`, `ARUCO_PHOTO`, `MANUAL_BOX`), `oc_x_mm`, `oc_y_mm`, `axis_ref_deg`, `oc_confidence` (`MEASURED_FOCIMETER`, `ESTIMATED`), `edge_type` (`V_BEVEL`, `SEMI_GROOVE`, `RIMLESS_DRILL`, `UNCUT`), `min_edge_thickness_mm`, `drill_holes_json`
   - **Verification Gate:** `verification_tier` (`UNVERIFIED_SELF_REPORTED`, `PRE_SCREENED`, `LAB_VERIFIED_FOCIMETRY`), `defect_grade`

2. **`frame_models` & `frame_traces`**
   - `a_mm`, `b_mm`, `dbl_mm`, `ed_mm`, `fcrv_d` (frame curve), `rim_type` (`FULL_RIM_ACETATE`, `FULL_RIM_METAL`, `SEMI_RIMLESS`, `RIMLESS_DRILL`), `relens_eligible` (bool), `temple_mm`
   - `trace_source` (`EXACT_OMA`, `CALIBRATED_PHOTO`, `PARAMETRIC_ENVELOPE`), `contour_r_mm`, `contour_l_mm`, `min_required_thickness_mm`

3. **`buyer_prescriptions`** (Encrypted at rest, restricted PII/PHI access)
   - `od_sph`, `od_cyl`, `od_axis`, `os_sph`, `os_cyl`, `os_axis`, `pd_mono_r_mm`, `pd_mono_l_mm`, `pd_confidence`, `ocht_r_mm`, `ocht_l_mm`, `rx_issue_date`, `rx_expiry_date`

4. **`lab_verifications`** (Immutable append-only QC log)
   - `lens_id`, `verifier_user_id`, `lab_id`, `focimeter_model`, `focimeter_iso8598_calibrated`, `measured_sph`, `measured_cyl`, `measured_axis`, `measured_prism_h`, `measured_prism_v`, `oc_marked` (bool), `measured_base_curve_d`, `measured_min_thickness_mm`, `surface_inspection_pass` (bool), `rejection_reason`, `verified_at`

---

## 5. End-to-End Verification & Matching Workflow

```mermaid
sequenceDiagram
    participant S as Seller / Partner Lab
    participant CV as CV Intake Worker
    participant DB as Postgres + S3
    participant B as Buyer
    participant M as Matching Engine
    participant L as Partner Optical Lab

    S->>DB: Upload Lens Rx Info + ArUco Photo (or .oma trace)
    CV->>S3: Rectify Photo via Homography & Extract Polygon
    CV-->>S: Return Contour Overlay + Quality Pre-Screen
    S->>DB: Confirm Contour -> Status: PRE_SCREENED (Unverified)

    B->>M: Submit Buyer Rx (OD/OS) + Monocular PD + Frame Prefs
    M->>DB: Pre-filter by (M, J0, J45) & ED Bounds
    M->>M: Run Optical Tolerance + Polygon Nesting + Bevel/Curve Rules
    M-->>B: Explainable Matches (Direct-Fit vs Re-Edge) + Verification Badge

    B->>DB: Reserve Lens(es) + Target Frame
    Note over S,L: Hard Safety Gate (if lens not yet LAB_VERIFIED)
    S->>L: Ship Loose Lens(es) to Partner Lab
    L->>DB: Perform ISO 8598-1 Focimetry, Spot OC/180°, Inspect Defects
    alt QC Fails (Wrong Rx / Cracks / Crazing)
        L-->>B: Auto-Cancel / Offer Alternative Match + Refund
    else QC Passes -> LAB_VERIFIED
        L->>L: Direct Mount or Re-Edge to Frame Trace
        L->>DB: Final Mounted Verification (ISO 21987 / ANSI Z80.1 + Prism Imbalance)
        L-->>B: Ship Verified Finished Spectacles
    end
```

---

## 6. Security, Privacy & Concurrency Safeguards

- **Single-Unit Inventory Locking:** Because each used lens is a unique physical item (`qty = 1`), reservation uses PostgreSQL optimistic/pessimistic locking (`SELECT ... FOR UPDATE` + timed checkout hold) to prevent race-condition double-booking.
- **PHI/Rx Isolation:** Prescription images and raw `buyer_prescriptions` are stored encrypted, decoupled from public marketplace catalog tables, and never exposed in seller or public logs.
- **Role-Based Access Control (RBAC):** Only verified `PARTNER_LAB` credentials (with registered focimeter metadata) can write `LAB_VERIFIED_FOCIMETRY` transitions; sellers and ML workers are blocked at both API and DB policy layers.
