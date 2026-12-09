# Research Source Ledger

All sources below were directly retrieved and inspected via MCP search tools (`ai-search-stack-mark`: Exa primary, Tavily fallback, plus free-direct academic indexes) on 2026-12-09.

---

## 1. Ophthalmic & Frame Standards

| ID | Standard / Document | Edition / Date | URL | Key Verified Findings |
| :--- | :--- | :--- | :--- | :--- |
| **S-01** | ISO 21987:2017 — *Ophthalmic optics — Mounted spectacle lenses* | Ed. 2, 2017-07 (confirmed 2023) | [ISO](https://www.iso.org/standard/65161.html) / [Preview PDF](https://preview.sist.si/sist-preview/65161/eb339d4bf0374be8b87f375056f646f5/ISO-21987-2017.pdf) / [iteh](https://standards.iteh.ai/catalog/standards/iso/afe80cd5-5bf6-460d-bfa1-a174aab3128f/iso-21987-2017) | Exact tolerances for mounted SV back vertex power (Table 1), cylinder axis (Table 3), and prism imbalance (Table 5); requires ISO 8598-1 focimeter. |
| **S-02** | ANSI Z80.1-2025 — *Ophthalmics - Prescription Ophthalmic Lenses - Recommendations* | 2025 (pub. Jan 2026; revises 2020) | [ANSI](https://webstore.ansi.org/standards/vc%20%28asc%20z80%29/ansiz802025) / [Vision Council](https://thevisioncouncil.org/blog/vision-council-announces-publication-ansi-z801-2025-prescription-ophthalmic-lenses) / [Vision Expo Handout](https://www.visionexpo.com/content/dam/sitebuilder/rna/vision-expo-west/2025/docs/handouts/24O4-ANSI-ASC-Z80.1-2025-Whats-New-Contact%20Lenses.pdf.coredownload.539609178.1-2025-Whats-New-Contact%20Lenses.pdf) | Covers edged, assembled, and uncut Rx dress lenses; adds prescribed prism tolerances (`±0.33 Δ ≤6 Δ`, `±0.5 Δ >6 Δ`); keeps axis error `<0.13 D` effective cylinder error. |
| **S-03** | ISO 8980-1:2017 — *Uncut finished spectacle lenses — Part 1* | Ed. 4, 2017-07 (confirmed 2023) | [ISO](https://www.iso.org/standard/65163.html) / [Preview PDF](https://preview.sist.si/sist-preview/65163/250823c2a5f64c5a8d4d256372852199/ISO-8980-1-2017.pdf) | Uncut finished SV & multifocal optical/geometrical tolerances; tighter axis tolerances than ISO 21987. |
| **S-04** | ISO 13666:2019 — *Spectacle lenses — Vocabulary* | 2019 (supersedes 2012) | [ISO TC 172/SC 7](https://www.iso.org/cms/%20render/live/en/sites/isoorg/contents/data/committee/05/37/53738/x/catalogue/) | Authoritative vocabulary for optical center, reference points, centration. |
| **S-05** | ISO 8598-1:2014 — *Optics and optical instruments — Focimeters — Part 1* | Ed. 1, 2014-09 (`ISO/CD 8598-1` Ed. 2 draft) | [ISO 2014](https://www.iso.org/standard/51053.html) / [ISO/CD Ed. 2](https://www.iso.org/standard/93605.html) | Requirements for general-purpose focimeters capable of demonstrating lens standard conformity. |
| **S-06** | ISO 8624:2020 — *Spectacle frames — Measuring system and vocabulary* | 2020 (confirmed 2025) | [ISO](https://www.iso.org/standard/75385.html) / [Preview PDF](https://cdn.standards.iteh.ai/samples/75385/a14df02a8d4e4ec7b09f1f42ad1a30b6/ISO-8624-2020.pdf) | Boxing system (`A`, `B`, `DBL`, `C` boxed centre); defines lens shape plane via groove apex rather than dummy lens. |
| **S-07** | VCA / OMA Data Communication Standard v3.14 (`DCS_v3.14_Final.pdf`) | v3.14 | [The Vision Council PDF](https://thevisioncouncil.org/sites/default/files/assets/media/DCS_v3.14_Final.pdf) | `TRCFMT`, `R=` polar radii (`0.01 mm`), `ZFMT`, `DBL`, `FBFCIN`/`FBFCUP` trace format for frame tracers and edgers. |

---

## 2. Academic Literature

| ID | Authors / Title / Venue | Date | URL / DOI | Key Verified Findings |
| :--- | :--- | :--- | :--- | :--- |
| **A-01** | Wilson et al., *Real Cost of Recycled Spectacles*, *Optom Vis Sci* | 2012-02 | [DOI](https://doi.org/10.1097/opx.0b013e318242cfae) | Only 7% of 275 donated spectacles usable; $20.49 societal delivery cost (>2x ready-made). |
| **A-02** | Ramke et al., *An assessment of recycled spectacles donated to a developing country* | 2006-08 | [DOI](https://doi.org/10.1111/j.1442-9071.2006.01306.x) | 62.7% had >1.00 DC or >0.50 D anisometropia; 30% broken/scratched; 13% satisfactory. |
| **A-03** | *Do recycled spectacles meet the refractive needs of a developing country?*, *Clin Exp Optom* | 2014-11 | [PubMed](https://pubmed.ncbi.nlm.nih.gov/25425093/) | Only 29/200 (14.5%) prescriptions matched at least one pair from 1,854 usable donated spectacles. |
| **A-04** | IAPB, *Position Paper on Recycled Spectacles* | 2020-10 | [PDF](https://www.iapb.org/wp-content/uploads/2020/10/Position-Paper-on-Recycled-Spectacles.pdf) | Advises against mass recycled pair programs due to matching failure, sorting costs, and wear/durability. |
| **A-05** | *Validity of a smartphone-based lensmeter for determining ophthalmic lens power*, *IOVS / ARVO* | 2024-06 | [ARVO](https://iovs.arvojournals.org/article.aspx?articleid=2800194) | Double-ring smartphone lensmeter: sphere diff `-0.18±0.13 D` (+), `+0.18±0.25 D` (-); cyl `0.29±0.21 DC`. |
| **A-06** | *Validation of a 3D printed smartphone-based lensmeter enhanced by AI*, *IOVS / PolyU* | 2025-06 | [PolyU](https://research.polyu.edu.hk/en/publications/validation-of-a-3d-printed-smartphone-based-lensmeter-enhanced-by/) | Within ±0.25 D: 68% spherical, 100% plano-cyl, 81% sphero-cylindrical. |
| **A-07** | *High-order Power Map and Low-order Lensmeter using a Smartphone Add-on*, *FiO* | 2015 | [DOI](https://doi.org/10.1364/fio.2015.fw5e.2) | Optical add-on (N=320): MAE `0.058±0.118 D` SPH, `0.076±0.152 D` CYL, `3.4±3.6°` axis. |
| **A-08** | *Enhanced transformer method (E2Trans) for surface defect segmentation of myopia control spectacle lenses*, *Optics Express* | 2025-03 | [DOI](https://doi.org/10.1364/oe.558277) | Segments 5 defect classes (notches, black spots, bubbles, fibers, scratches) under controlled optical lighting. |
| **A-09** | *Developing a Deep Learning-Based Defect Detection System for Ski Goggles Lenses*, *Axioms* | 2023-04 | [DOI](https://doi.org/10.3390/axioms12040386) | MobileNetV3-FPN + Faster-RCNN with controlled lighting setup; dataset on GitHub. |
| **A-10** | *YOLO Network For Defect Detection In Optical lenses* | 2025-02 | [arXiv](https://arxiv.org/abs/2502.07592) | Highlights requirement for controlled lighting to suppress glare/reflections. |

---

## 3. Industry Practice, Economics, Regulation & Software

| ID | Source | Date | URL | Key Verified Findings |
| :--- | :--- | :--- | :--- | :--- |
| **I-01** | Visionix, *The Power of Prefinished Lenses* | 2025-11 | [Visionix](https://blog.visionix.com/en-us/testimonials/the-power-of-prefinished-lenses-maximizing-profit-in-your-in-house-finishing-lab) | Prefinished SV Poly+AR stock: `$7.10/pair` wholesale vs `$75–$104/pair` custom generated. |
| **I-02** | Sweep Optical Wholesale Pricing | 2023-03 | [PDF](https://sweepoptical.com/wp-content/uploads/SWEEP-WHOLESALE-PRICING-2023D.pdf) | Add-on costs: Hi-index 1.67 `+$63`, 1.74 `+$50/+`, Transitions `+$100`, Polarized `+$115`. |
| **I-03** | Nassau Laboratory Price List | 2012 | [PDF](https://www.nassau247.com/customer/pricelist/Laboratory%20Services%20%20Update%20Aug%2028%202012.pdf) | Edge & mount fees (`$7.00–$10.50` standard/groove, `$22.50–$25.50` drill) + ECP-provided surcharge. |
| **I-04** | FDA `21 CFR 801.410` — Impact-Resistant Lenses | Current (2025) | [eCFR](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-801/subpart-H/section-801.410) | Glass Rx lenses require individual drop-ball testing after edging; plastic batch-tested. |
| **I-05** | Eyecare Business, *Fix and Fit (Re-edging)* | 2005-09 | [Article](https://eyecarebusiness.com/issues/2005/september/fix-and-fit/) | Practical re-edging constraints: new DBL ≥ old DBL (for nasal shift), 180° axis alignment, bevel maintenance. |
| **I-06** | 2020 Magazine, *Lenses Under Pressure* & *Optical Bliss* | 2011 / 2014 | [Stress](https://www.2020mag.com/article/lenses-under-pressure-the-real-story-of-stress-fractures) / [Bevel](https://www.2020mag.com/article/optical-bliss) | Base curve / bevel mismatch causes eyewire stress, AR crazing, and lens pop-out. |
| **I-07** | Vision Expo 2024, *Frame & Lens Making the Perfect Match* | 2024 | [PDF](https://www.visionexpo.com/content/dam/sitebuilder/rna/vision-expo-west/2024/docs/courses/course-handouts/35O4-Frame-and-Lens-Making-a-Perfect-Match.pdf.coredownload.224461472.pdf) | Base curve should match demo lens/frame within `1.0 D`. |
| **I-08** | Lensabl, *Lens Replacement Eligibility* | Current | [Lensabl](https://www.lensabl.com/pages/lens-replacement-eligibility) | Lists frames unsafe for relensing (screwless metal, buffalo horn, shield, aged/brittle). |
| **I-09** | Frames Data API | Current | [Frames Data](https://fdapi.framesdata.com/scalar/v1) | Commercial frame catalog API (`A`, `B`, `DBL`, `ED`, SKUs, optional Tracing Points). |
| **I-10** | `NrivYuki/vca-guide`, `vca-ptn-converter`, `vca-lens-simulator` | Current | [vca-guide](https://github.com/NrivYuki/vca-guide) / [simulator](https://github.com/NrivYuki/vca-lens-simulator) | MIT-licensed JS VCA/OMA parser & 3D thickness/bevel simulator. |
| **I-11** | `pyclipper` / `Shapely` / `pyFit-agentic-polygon-nesting` | Current | [GitHub](https://github.com/badass-data-science/pyFit-agentic-polygon-nesting) | Exact Minkowski / inward offset / polygon containment algorithms in Python. |
| **I-12** | OpenCV ArUco / Homography Measurement (`visioncore`, `PhotoMeasure`) | Current | [visioncore](https://github.com/kirankotari/visioncore) / [Pysource](https://pysource.com/2021/05/28/measure-size-of-an-object-with-opencv-aruco-marker-and-python/) | Planar homography calibration accuracy (`~1–3%` naive; higher with ArUco + flat-plane placement). |
