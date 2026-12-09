# 06 — Implementation Approach Comparison

This document compares credible engineering approaches across the five core technical subsystems, distinguishing **established deterministic methods** from **experimental CV/ML** proposals.

---

## 1. Optical Compatibility Matching Engine

| Criterion | Approach A: Rule-Based Scalar Tolerances (`ANSI` / `ISO` Tables) | Approach B: Power-Vector (`M, J0, J45`) + Matrix Prentice + Guard-Banded Standard Rules (**Recommended**) | Approach C: ML/Similarity Scoring ("Match %") |
| :--- | :--- | :--- | :--- |
| **Technical Correctness** | Moderate (handles standard axis/power, often misses oblique-cylinder cross-prism & rotation equivalence). | **High.** Exact algebraic handling of transposition, `180°` axis periodicity, rotational blur $\Delta C_{\text{eff}} = 2|C|\sin(\Delta\theta)$, and 2×2 power-matrix prism imbalance. | **Low / Unsafe.** Cannot guarantee `ISO 21987` / `ANSI Z80.1` boundary compliance. |
| **Explainability** | High. | **Very High** (outputs exact dioptric, angular, and prismatic margins). | Poor (opaque score). |
| **Complexity & Cost** | Low (~150 LOC). | Low-Moderate (~400 LOC pure Python/NumPy). Zero infra cost. | High (training data, validation, liability). |
| **Maturity** | Established. | **Established** (Thibos power vectors & Keating dioptric matrices are textbook ophthalmic optics). | Experimental / Unsuitable. |

**Recommendation:** **Approach B.** Pure deterministic mathematics with SQL/index pre-filtering on `(M, |C|, SPH)` buckets.

---

## 2. Geometric Lens-to-Frame Fit Evaluation

| Criterion | Approach A: Parametric Boxing (`A, B, DBL, ED` Formulas) | Approach B: 2D Polygon Containment (`Shapely` + `pyclipper` Inward Offset & Bounded Rotation) (**Recommended**) | Approach C: Full 3D Mesh / Ray-Traced Surface Intersection |
| :--- | :--- | :--- | :--- |
| **Accuracy & Safety** | **Insufficient** for previously edged lenses (`OC` is off-center and lens is non-circular; `ED` formulas assume circular blanks!). | **High.** Models arbitrary asymmetric lens silhouettes, off-center `OC`, drill-hole exclusion zones, kerf margin `δ`, and exact rotation window `θ`. | Highest, but requires `3D` sag maps (`ZFMT`) unavailable from consumer photos. |
| **Compute Cost** | Trivial (`<1 ms`). | Fast (`~0.5–2 ms` per candidate pair in C-backed `Shapely`/`Clipper2`; `<50 ms` total after SQL/bounding-box pre-filter). | Heavy (`50–500 ms` per pair). |
| **Libraries** | Standard math. | `Shapely 2.x` (`GEOS` C++) + `pyclipper` (`Clipper2` C++), MIT/BSD open-source. | `trimesh`, `Open3D` (high complexity). |
| **Maturity** | Standard *only* for circular uncut blanks. | **Established** in CAD/sheet-nesting engineering. | Specialized CAD/CAM. |

**Recommendation:** **Approach B**, using Approach A (`ED` / bounding-box dimensions) strictly as a fast database pre-filter before running Approach B on surviving candidates.

---

## 3. Lens Contour Acquisition (Seller Intake)

| Criterion | Approach A: Manual Dimensions (`A, B`) Only | Approach B: Printable ArUco Calibration Mat + OpenCV Planar Homography (**Recommended Consumer**) | Approach C: `.oma` / `.vca` Optical Tracer Upload (**Recommended Partner**) |
| :--- | :--- | :--- | :--- |
| **Accuracy** | Poor (`±2–5 mm`, misses shape corners). | Good (`±0.5–1.5 mm` with flat concave-down placement & tilt check). | **Gold Standard (`±0.05 mm`).** |
| **User Friction** | Low, but unsafe for re-edging. | Low-Moderate (print PDF once or place ISO credit card; take top-down photo). | Zero friction for optical labs; impossible for home sellers. |
| **Dependencies** | None. | `opencv-contrib-python` (`cv2.aruco`, `findHomography`), `rembg`/adaptive edge segmentation. | Pure text parser (~200 LOC based on `DCS v3.14`). |
| **Maturity** | Unsuitable alone. | **Established** in CV metrology, requires `2.0 mm` safety erosion buffer. | **Industry Standard.** |

**Recommendation:** Support **Approach C** as first-class input for labs/opticians (`δ = 1.0 mm`), and **Approach B** for consumer sellers (`δ = 2.0 mm` safety buffer + mandatory user overlay confirmation).

---

## 4. Optical Verification & Surface Condition Inspection

| Criterion | Approach A: Pure Smartphone App + Deep Learning Scratch Detection | Approach B: Two-Tier Pipeline — CV Intake Triage + Mandatory ISO 8598-1 Lab Focimetry (**Recommended**) | Approach C: Lab-Only (No Digital Intake Pre-Screening) |
| :--- | :--- | :--- | :--- |
| **Regulatory & Clinical Safety** | **Unsafe.** Published smartphone apps achieve `±0.18–0.29 D` error and fail ISO/ANSI `±0.12–0.13 D` thresholds; DL defect models degrade under home glare. | **High.** Prevents junk listings from wasting lab shipping via CV triage, while guaranteeing safety via physical focimetry (`ISO 8598-1`) & human inspection. | High, but high shipping waste on unusable scratched/wrong-Rx lenses. |
| **Cost & Latency** | Low unit cost, unacceptable defect/liability risk. | Balanced: lightweight CV pre-screen (`$0` / CPU inference) cuts lab rejection rates; lab QC ensures compliance. | High wasted shipping & handling. |
| **Maturity** | Experimental for home consumers. | **Established clinical workflow + assistive CV.** | Established (low tech). |

**Recommendation:** **Approach B.** Never allow ML/CV to bypass physical focimetry.

---

## 5. Frame Catalog & Discovery Architecture

| Criterion | Approach A: Licensed Commercial Catalog (`FramesData API`) Only | Approach B: Hybrid Open/Partner Trace Catalog + Parametric Envelope Fallback (**Recommended MVP**) |
| :--- | :--- | :--- |
| **Upfront Cost** | High (commercial API subscription + Tracing Points add-on). | **Zero upfront licensing cost**; upgrades cleanly to `FramesData` in Phase 2/3. |
| **Trace Coverage** | Broad North American brand coverage. | Starts curated (50–200 high-fit starter frames traced via partner lab + buyer BYOF photo trace) and grows with community/lab `.oma` uploads. |
| **Reliability** | High for covered SKUs. | High for traced frames; clearly labeled `VERIFY_FRAME_TRACE` for parametric-only frames. |

**Recommendation:** **Approach B** for Phase 1–2, adding `FramesData` connector abstraction so commercial catalog sync can plug in cleanly later without refactoring the matching engine.
