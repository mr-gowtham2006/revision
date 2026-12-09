# 05 — Feature Proposals & Prioritization

All features below are separated into release tiers. None are silently assumed approved; items marked **PROPOSED** await user review.

---

## Tier 1: Essential for Initial Release (MVP)

| ID | Feature | Status | Purpose & Technical Requirements | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| **FEAT-01** | **Optical Rx Normalization & Power-Vector Engine** | **CONFIRMED** | Parses `+`/`-` cylinder notation, normalizes to minus-cylinder & `(M, J0, J45)`, evaluates `ANSI Z80.1-2025` & `ISO 21987:2017` tolerances with guard-banding. | Optical spec ([08](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/08_OPTICAL_AND_GEOMETRIC_SPECIFICATIONS.md)) |
| **FEAT-02** | **2D Lens-to-Frame Geometric Nesting Engine** | **CONFIRMED** | Uses `Shapely` + `pyclipper` to evaluate Direct-Fit and Re-Edge containment (`Ω_frame ⊂ Ω_lens ⊖ δ`) under valid OC alignment and axis rotation bounds. | Frame traces & lens silhouettes |
| **FEAT-03** | **Explainable Match Report Generator** | **CONFIRMED** | Outputs structured per-criterion pass/fail/margin breakdown (power Δ, axis Δ, induced prism Δ, radial clearance mm, bevel compatibility, economic value). | FEAT-01, FEAT-02 |
| **FEAT-04** | **VCA/OMA (`.oma`/`.vca`) Trace Parser & Exporter** | **PROPOSED** | Reads `TRCFMT` / `R=` / `DBL` / `FCRV` from optical tracers and exports lab-ready edging/verification job packets. | DCS v3.14 spec |
| **FEAT-05** | **Calibrated Photo-to-Contour Intake (ArUco Mat)** | **PROPOSED** | Printable PDF calibration mat + OpenCV homography + background segmentation so consumer sellers can capture scaled 2D lens silhouettes. | OpenCV backend |
| **FEAT-06** | **Verification State Machine & Lab QC Portal** | **CONFIRMED** | Hard separation between `UNVERIFIED`, `PRE_SCREENED`, and `LAB_VERIFIED_FOCIMETRY`; partner optician portal to record focimeter readings, OC spot, base curve, thickness, and pass/fail. | Auth & RBAC |
| **FEAT-07** | **Frame Recommendation Engine & Catalog** | **PROPOSED** | Recommends frames compatible with matched loose lenses (filtering by contour fit, rim type, base curve, and buyer bridge/width preferences). | FEAT-02, Frame DB |
| **FEAT-08** | **Total Cost vs. New Lens Benchmark Indicator** | **PROPOSED** | Displays estimated total cost (used lens + edging + verification + shipping) vs typical new lens price so buyers avoid uneconomic matches. | Pricing rules |

---

## Tier 2: Recommended Improvements (High Reliability & Adoption)

| ID | Feature | Status | Purpose & Technical Requirements | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| **FEAT-09** | **Partner Lab Bulk Inventory Importer (CSV + `.oma`)** | **PROPOSED** | Lets optical labs/practices upload surplus, cancelled-order, or donated pre-verified SV lenses in bulk to solve marketplace cold-start sparsity. | FEAT-04, FEAT-06 |
| **FEAT-10** | **Interactive 2D/3D Fit & Clearance Visualizer** | **PROPOSED** | Browser SVG/Canvas overlay showing the target frame outline nested inside the loose lens silhouette, marking `OC`, rotation angle `θ`, and tightest edge clearance in mm (inspired by `vca-lens-simulator`). | FEAT-02 |
| **FEAT-11** | **Buyer Rx Watchlist & Automated Match Alerts** | **PROPOSED** | Notifies buyers when a newly listed/verified loose lens matches their saved Rx + PD + frame constraints. | FEAT-01, FEAT-02 |
| **FEAT-12** | **Lens Rx Paper / Card OCR Intake Assist** | **PROPOSED** | Extracts buyer Rx (`SPH/CYL/AXIS/PD`) from uploaded prescription photo with mandatory human confirmation before search. | OCR / Vision API |
| **FEAT-13** | **Automated Photo Glare & Gross-Defect Pre-Screener** | **PROPOSED** | Rejects blurry/glare-obscured seller photos and flags obvious cracks/heavy scratches at upload time *before* shipping to a verification lab. | OpenCV / Lightweight CV |

---

## Tier 3: Optional Advanced Features (Post-MVP)

| ID | Feature | Status | Purpose & Technical Requirements | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| **FEAT-14** | **Commercial Frame Catalog Integration (FramesData API)** | **PROPOSED** | Expands frame recommendation coverage to thousands of current retail frame SKUs + Tracing Points (requires commercial subscription). | Budget / Partner license |
| **FEAT-15** | **3D Edge-Thickness & Bevel Profile Estimator** | **PROPOSED** | Estimates final edge thickness after re-edging using lens material index, center thickness, Rx power, and frame trace (validates semi-rimless `≥2.0 mm` feasibility prior to cutting). | FEAT-04, Optical thickness math |
| **FEAT-16** | **Complete Used Spectacles Mode (Split or Intact)** | **UNRESOLVED** | Allows listing intact used glasses either as "Direct-Wear Pair" (tight match on OD+OS+PD+frame) or "Harvestable Frame + 2 Loose Lenses". | User scope decision |
| **FEAT-17** | **Bring-Your-Own-Frame (BYOF) Tracer / Photo Match** | **PROPOSED** | Buyer photographs their existing frame's demo/old lens on the ArUco mat (or selects frame SKU) to find compatible loose lenses in inventory. | FEAT-05, FEAT-02 |

---

## Tier 4: Future Possibilities (Long-Term R&D)

| ID | Feature | Status | Purpose & Technical Requirements | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| **FEAT-18** | **Multifocal / Bifocal / Progressive Expansion** | **PROPOSED (DEFERRED)** | Requires segment/corridor height (`OCHT`/`seg height`), near addition verification (`Table 2/4` of `ISO 21987`), and far stricter tilt/wrap/laser-engraving mapping. High failure risk on used lenses—defer until SV pipeline is proven. | Clinical validation |
| **FEAT-19** | **Smartphone Add-On Optical Pre-Screener Integration** | **PROPOSED (DEFERRED)** | Optional integration with FDA/CE-cleared lens scanning SDK (e.g., `6over6`/Luna) or standardized optical target jig for higher-accuracy seller pre-screening. | Commercial licensing / R&D |
| **FEAT-20** | **Direct Optical Lab Edger Queue Integration (DCS/OMA)** | **PROPOSED (DEFERRED)** | Automated VCA/OMA job ticket push directly to partner lab edger software (e.g., Nidek/Essilor/Santinelli queues). | Partner lab IT integration |
