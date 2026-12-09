# 02 — Existing Solutions, Literature & Open-Source Landscape

This document summarizes independent research across academic literature, clinical eyewear programs, commercial optical services, industry data standards, and open-source software repositories.

---

## 1. Academic & Humanitarian Research on Used Spectacle Reuse

| Study / Source | Methodology & Sample | Key Quantitative Findings | Implications for REV PROJ |
| :--- | :--- | :--- | :--- |
| **Wilson et al. (2012)**, *Real Cost of Recycled Spectacles*, *Optometry and Vision Science* ([DOI](https://doi.org/10.1097/opx.0b013e318242cfae)) | Cost-minimization & usability audit of 275 donated spectacles across two batches. | Only **7%** of donated spectacles were suitable for use. Societal delivery cost was **US$20.49/pair**, over **2x** the cost of supplying new ready-made spectacles. | Donated complete pairs fail because sorting, cleaning, and verification overhead kills unit economics when yield is 7%. REV PROJ must avoid low-value commodity lenses and enforce strict pre-filtering. |
| **Ramke et al. (2006)**, *An assessment of recycled spectacles donated to a developing country* ([DOI](https://doi.org/10.1111/j.1442-9071.2006.01306.x)) | Examined 102 donated spectacles against refractive errors of 320 recipients. | **62.7%** had `>1.00 DC` astigmatism or `>0.50 D` anisometropia; **30%** broken/scratched; **50%** poor cosmetic fit. Only **13%** satisfactory. Estimated cache needed **5,538** pairs to cover simple spherical needs. | Coupling OD + OS + frame in one donated pair causes combinatorial failure. **Decoupling OD and OS as loose lenses** directly attacks the `62.7%` anisometropia/pair-mismatch failure mode—*provided* lens quality and frame geometry still hold. |
| **Clin Exp Optom (2014)**, *Do recycled spectacles meet the refractive needs of a developing country?* ([PubMed](https://pubmed.ncbi.nlm.nih.gov/25425093/), [DOI](https://doi.org/10.1111/cxo.12217)) | Matched 1,854 usable donated spectacles against 200 real patient prescriptions. | Only **29 of 200 (14.5%)** prescriptions matched at least one pair in the 1,854-pair cache. | Confirms that even large complete-pair inventories yield poor match rates when OD, OS, and frame are coupled. |
| **IAPB Position Paper (2020)**, *Position Paper on Recycled Spectacles* ([PDF](https://www.iapb.org/wp-content/uploads/2020/10/Position-Paper-on-Recycled-Spectacles.pdf)) | Policy review by the International Agency for the Prevention of Blindness. | Discourages recycled spectacle distribution for mass URE programs due to low match rates, durability concerns, and sorting costs compared to low-cost new spectacles. | REV PROJ should **not** position itself against `$3–$7` ready-made readers or basic CR-39 stock pairs; its real niche is **high-value specialty lenses** and **surplus/cancelled-order lenses**. |

---

## 2. Commercial Analogues & Adjacent Services

No commercial platform currently matches **previously used loose prescription lenses** to buyers and new frames. Adjacent services fall into three categories:

1. **Frame-First Mail-In Relensing (`Lensabl`, `ReplaceALens`, `RenewLens`, `Boomerang`)**
   - *Model:* Buyer mails an existing frame; the lab traces the frame and cuts **brand-new** lenses to fit.
   - *Relevant Lesson:* [Lensabl's eligibility matrix](https://www.lensabl.com/pages/lens-replacement-eligibility) documents real-world frame hazards that break or reject relensing (buffalo horn, screwless metal frames, brittle/aged vintage plastics, shield lenses, extreme wrap). REV PROJ must mirror these frame-eligibility constraints.
2. **Pre-Cut Plano Sunglass Replacement (`LenzFlip`, `Fuse`, `Revant`)**
   - *Model:* SKU-based frame finder sells **new** CNC-cut non-Rx/Rx lenses matched to known sunglass model numbers (`SKU` stamped on inner temple).
   - *Relevant Lesson:* Direct-fit lens swapping works reliably **only when the exact frame SKU/trace is known**.
3. **Resale of Complete Used Frames/Glasses (`eBay`, `Poshmark`, `FrameSwap`)**
   - *Model:* Buyers buy complete second-hand spectacles primarily for the **frame** and discard the old prescription lenses.
   - *Gap:* Discarded lenses are wasted because no tool verifies their optical power, maps their usable contour, or matches them to a compatible buyer + frame.

---

## 3. Smartphone Lensometry & Optical Inspection Tools

| Technology / Study | Mechanism | Reported Accuracy vs. Clinical Focimeter | Fit for REV PROJ |
| :--- | :--- | :--- | :--- |
| **6over6 / Luna (`GlassesOn` / `myRx Lens Scanner`)** | Proprietary computer-vision target-distortion scan (8 patents; FDA Class 1 exempt / CE self-declared Class 1). | Vendor claims compliance with national lensmeter standards; B2B commercial licensing required. | Viable *only* if commercially licensed for preliminary screening; still not a substitute for physical lab focimetry of loose edged lenses + surface defect QC. |
| **IOVS Smartphone Lensmeter (2024)** ([ARVO](https://iovs.arvojournals.org/article.aspx?articleid=2800194)) | Smartphone camera + lens holder + double-ring magnification target (`N` trial lenses `-10 D` to `+5 D`). | Sphere mean diff: `-0.18 ± 0.13 D` (plus), `+0.18 ± 0.25 D` (minus). Cylinder mean diff: `0.29 ± 0.21 DC`. | **Exceeds ISO 21987 / ANSI Z80.1 tolerances** (`±0.12–0.13 D`). Useful for triage/pre-screening (`±0.50 D` bucket), **unsafe** for final verification. |
| **PolyU 3D-Printed AI Lensmeter (2025)** ([PolyU](https://research.polyu.edu.hk/en/publications/validation-of-a-3d-printed-smartphone-based-lensmeter-enhanced-by/)) | 3D-printed phone jig + AI target analysis. | Only **68%** of spherical and **81%** of sphero-cylindrical measurements fell within `±0.25 D`. | Confirms smartphone cameras cannot replace ISO 8598-1 focimetry for final dispensing. |
| **Smartphone Add-On Wavefront/Target (2015)** ([DOI](https://doi.org/10.1364/fio.2015.fw5e.2)) | Custom optical smartphone add-on (`N=320`). | MAE: `0.058 ± 0.118 D` SPH, `0.076 ± 0.152 D` CYL, `3.4° ± 3.6°` Axis. | Better, but requires dedicated calibrated hardware add-on and still has `±3.6°` SD axis error (exceeds `±2°` limit for `>1.50 DC`). |
| **Deep Learning Lens Surface Defect Detection** ([Optics Express 2025](https://doi.org/10.1364/oe.558277); [Axioms 2023](https://doi.org/10.3390/axioms12040386); [arXiv:2502.07592](https://arxiv.org/abs/2502.07592)) | YOLO / MobileNetV3-FPN / Transformer segmentation under controlled dark-field/diffuse lighting. | High mAP under **controlled lab lighting**, poor generalization under uncontrolled household glare (`Roboflow` small datasets show `29.6% mAP@50` on noisy scratch sets vs `98.3%` on clean studio sets). | Useful as an **intake photo quality & gross-defect pre-screener**, not a standalone pass/fail safety certifier. |

---

## 4. Industry Standards & Open-Source Software Ecosystem

### Key Data & Optical Standards Found
- **The Vision Council Data Communication Standard (VCA / OMA DCS v3.14)** ([PDF](https://thevisioncouncil.org/sites/default/files/assets/media/DCS_v3.14_Final.pdf)): Universal ASCII/binary protocol between frame tracers, labs, and lens edgers. Stores exact 2D lens contours (`TRCFMT`, `R=` radii in `0.01 mm`), sag/curve (`ZFMT`, `FCRV`), `DBL`, `MINEDG`, bevel profiles (`ETYP`), and drill-hole coordinates (`DRILLE`).
- **Frames Data API** ([fdapi.framesdata.com](https://fdapi.framesdata.com/scalar/v1)): Commercial North American catalog API providing frame styles, SKUs/UPCs, `A`, `B`, `DBL`, `ED`, and optional Tracing Points (requires paid commercial subscription).

### Open-Source Tools Discovered
| Repository / Project | Language / Stack | Capabilities | Relevance to REV PROJ |
| :--- | :--- | :--- | :--- |
| **[NrivYuki/vca-guide](https://github.com/NrivYuki/vca-guide)**, **[vca-ptn-converter](https://github.com/NrivYuki/vca-ptn-converter)**, **[vca-lens-simulator](https://github.com/NrivYuki/vca-lens-simulator)** | JS (MIT License) | Parses/writes `.vca`/`.oma` traces, converts SVG/DXF/VCA, computes 3D lens edge/center thickness & bevel placement from Rx + trace. | **Directly reusable reference algorithms & MIT-licensed VCA parser logic** for REV PROJ's trace ingestion and thickness/bevel modeling. |
| **[eeng/lens_protocol](https://github.com/eeng/lens_protocol)** | Ruby | OMA/VCA protocol parser and builder. | Reference for DCS packet formatting if integrating with optical edgers. |
| **[Sayf-01/Iris-CodeML2026](https://github.com/Sayf-01/Iris-CodeML2026)** & **[fahsinz/PhotoMeasure](https://github.com/fahsinz/PhotoMeasure)** | Browser / Python OpenCV | Planar homography rectification + contour measurement (`A`, `B`, perimeter in mm) from photos. | Demonstrates practical feasibility of calibrated photo-to-polygon lens contour extraction. |
| **[badass-data-science/pyFit-agentic-polygon-nesting](https://github.com/badass-data-science/pyFit-agentic-polygon-nesting)** / **`Shapely` + `pyclipper` (Clipper2)** | Python / C++ bindings | Exact polygon offsetting (Minkowski / inward kerf), containment tests, and No-Fit Polygon (NFP) placement. | Ideal deterministic core for REV PROJ's **Lens-to-Frame Geometric Nesting Engine**. |
