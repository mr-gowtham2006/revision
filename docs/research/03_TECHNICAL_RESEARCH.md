# 03 — Technical Research Findings

This document synthesizes independent technical findings across ophthalmic optics, geometric edging physics, frame cataloging, computer vision, and regulatory compliance.

---

## 1. Applicable Optical Standards & Current Editions

Verification of standard editions and actual scopes (as of December 2026):

| Standard | Current Edition | Actual Scope & Applicability to REV PROJ |
| :--- | :--- | :--- |
| **ISO 21987:2017** ([ISO](https://www.iso.org/standard/65161.html)) | Edition 2 (2017-07, confirmed 2023) | **Mounted spectacle lenses** relative to the prescription order. Governs final verification of lenses mounted in the buyer's frame (back vertex power, cylinder axis, addition power, and **binocular prism imbalance**). |
| **ISO 8980-1:2017** ([ISO](https://www.iso.org/standard/65163.html)) | Edition 4 (2017-07, confirmed 2023) | **Uncut finished** single-vision and multifocal lenses. Tighter axis tolerances than ISO 21987 because mounting margin is not yet consumed. Useful when REV PROJ ingests **uncut surplus** lenses. |
| **ISO 13666:2019** ([ISO TC 172](https://www.iso.org/cms/%20render/live/en/sites/isoorg/contents/data/committee/05/37/53738/x/catalogue/)) | 2019 (supersedes withdrawn 2012/1998) | **Ophthalmic optics vocabulary** (defines optical center, prism reference point, centration point, reference points). |
| **ISO 8598-1:2014** ([ISO](https://www.iso.org/standard/51053.html)) | Edition 1 (2014-09, confirmed 2019; Ed. 2 `ISO/CD 8598-1` in committee draft) | **General-purpose focimeters (lensometers)** used to verify vertex power, axis, and prism. Defines minimum instrument accuracy required for compliance verification. |
| **ISO 8624:2020** ([ISO](https://www.iso.org/standard/75385.html)) | 2020 (confirmed 2025; supersedes 2011) | **Spectacle frame boxing system** (`A`, `B`, `DBL`, `ED`, boxed center `C`, plane of lens shape based on frame groove apex). |
| **ANSI Z80.1-2025** ([ANSI](https://webstore.ansi.org/standards/vc%20%28asc%20z80%29/ansiz802025)) | 2025 (published Jan 2026; revises 2020) | **US Prescription Ophthalmic Lenses** (edged, assembled, and applicable uncut specs). Adds explicit tolerances for **prescribed prism** (`±0.33 Δ` for `≤6 Δ`, `±0.50 Δ` for `>6 Δ`), updated transmittance attenuation tolerances, and revised optical/mechanical summary table. |

### Key Finding on Standard Applicability
A **loose previously edged lens** sits in an intermediate state not explicitly anticipated by ISO 8980-1 (uncut circular blanks) or ISO 21987 (already mounted):
- If **direct-mounted** without re-edging, the loose lens *already* carries any prior mounting axis/bevel constraints and must meet **ISO 21987 / ANSI Z80.1** once mounted.
- If **re-edged**, the lab must leave enough **tolerance budget** so that `intake focimetry error + re-edging blocking/axis error` does not push the final mounted pair outside ISO 21987 / ANSI Z80.1!

---

## 2. Optical Physics & Hidden Constraints of Reusing Loose Lenses

### A. Why "Rotating a Lens" Works (and When It Fails)
A single-vision lens without ground prism is **rotationally symmetric around its Optical Center (`OC`)** in power profile (if spherical) or `180°`-periodic in cylinder axis (`(A + θ) mod 180°`).
- **Spherical lenses (`|CYL| < 0.12 D`):** Can be rotated by any angle `θ ∈ [0°, 360°)` during re-edging to maximize geometric fit inside a target frame!
- **Astigmatic lenses (`|CYL| ≥ 0.12 D`):** Rotation `θ` is **locked** to `(A_target - A_lens) ± Δθ_tol` (plus `180°` flip). Rotating further induces cross-cylinder blur error $\Delta C_{\text{eff}} = 2 |C| \sin(\Delta\theta)$.
- **Hidden failure mode — Aspheric / Atoric / Freeform SV lenses:** Position-specific or digitally surfaced freeform single-vision lenses are designed around a specific optical center height (`OCHT`), pantoscopic tilt, and wrap (`FCRV`). Rotating them `180°` or decentering them far from their design center introduces off-axis oblique astigmatism, even if focimeter power at the `OC` reads accurately! **Action:** Seller/lab intake must flag freeform/digital SV engravings (micro-etched markings) when present.

### B. Optical Center (`OC`) Offset & Binocular Prism Imbalance
On an uncut `70 mm` blank, the `OC` is at the geometric center, giving `35 mm` radius in all directions. On a **previously edged loose lens**, the `OC` was already decentered for the *original* wearer's PD and frame `A+DBL`!
- Example: If the original wearer had a small PD (`56 mm`) in a wide frame (`54-18`, `FPD = 72 mm`), each lens was decentered nasally by `(72 - 56)/2 = 8 mm`. The lens has plenty of **temporal** material left, but very little **nasal** material from the `OC`!
- Trying to place that lens into a frame/PD requiring *less* nasal decentration can run out of nasal lens material even when `ED_lens > ED_frame`.
- **Conclusion:** Matching **must** locate the actual `OC` coordinates relative to the lens contour—comparing `A`, `B`, `ED` bounding boxes alone is mathematically invalid.

### C. Edge Bevels, Grooves & Drill-Mounts (Physical Compatibility)
Optical edgers cut distinct edge profiles ([Opterio](https://www.opterio.com/learn/edger-operation-abo); [2020 Magazine](https://www.2020mag.com/article/optical-bliss)):
1. **V-Bevel (Full-rim metal / acetate):** Protruding ridge around the lens edge. Can potentially be re-edged smaller into a new V-bevel, or flattened into a semi-rimless groove **only if** the new frame aperture is smaller by at least the bevel depth (`~1.0–1.5 mm` radial margin) and minimum edge thickness suffices (`≥ 1.8–2.2 mm` for grooving/drilling).
2. **Grooved (Semi-rimless nylon cord):** Has a recessed channel cut into the edge. Cannot be direct-fitted into a V-bevel frame without slipping/stress; re-edging smaller removes the old groove only if radial margin `≥ 1.5–2.0 mm`.
3. **Rimless / Drilled:** Contains through-holes. Re-edging to a full-rim frame requires the target aperture to **completely cut away** the old drill holes; otherwise structural cracks propagate from the holes.
4. **High-Curve / Step-Bevel / Shelf-Bevel:** Specialty bevels for wrap frames generally cannot be safely re-edged into flat dress frames.

### D. Base Curve (`FCRV`) & Coating Stress
Per [Vision Expo 2024](https://www.visionexpo.com/content/dam/sitebuilder/rna/vision-expo-west/2024/docs/courses/course-handouts/35O4-Frame-and-Lens-Making-a-Perfect-Match.pdf.coredownload.224461472.pdf) and [2020 Magazine](https://www.2020mag.com/article/lenses-under-pressure-the-real-story-of-stress-fractures):
- Lens front base curve should match frame eyewire curve within **`±1.0 D`** (exception: certain minus lenses in steeper frames with guided bevel placement).
- Forcing a flat lens (`2-base`) into a curved frame (`6-base`) or over-sizing causes frame tension, **AR coating crazing** (micro-cracking under thermal/mechanical stress), and lens pop-out.
- Older polycarbonate/AR lenses can craze simply from the clamping chuck pressure of an edger during re-blocking (`2020 Magazine`).

---

## 3. Economics & Supply-Side Reality

Evidence from wholesale lab pricing ([Visionix 2025](https://blog.visionix.com/en-us/testimonials/the-power-of-prefinished-lenses-maximizing-profit-in-your-in-house-finishing-lab), [Sweep Optical 2023](https://sweepoptical.com/wp-content/uploads/SWEEP-WHOLESALE-PRICING-2023D.pdf), [OpticianWorks](https://opticianworks.com/lesson/4-in-house-lens-inventories/)):
- **New Prefinished Stock SV Pair (CR-39 / Polycarbonate + AR):** `$3.00 – $7.10 / pair` wholesale.
- **New Custom-Surfaced / Specialty SV Pair:** `$75 – $104 / pair` wholesale (Poly + Premium AR), plus add-ons (`+$50–$63` High-Index 1.67/1.74, `+$100` Transitions, `+$115` Polarized).
- **Lab Edging & Mounting Service Only (ECP-provided lenses):** `~$7.00 – $25.50 / pair` wholesale (higher for drill-mount) plus shipping & focimetry QC.

**Engineering Implication:**
The platform must explicitly classify matches into economic viability tiers:
- **High Value:** Direct-fit matches (no edging cost) OR specialty/high-index/high-Rx lenses where `used_lens + edging + verification < 50%` of new replacement cost.
- **Low Value Warning:** Low-power clear CR-39 needing re-edging — warn the buyer when new stock lenses cost the same or less.

---

## 4. Legal & Regulatory Constraints (Critical Findings)

1. **US Impact Resistance (`21 CFR 801.410`):**
   - Every prescription glass lens must be **individually** drop-ball tested (`5/8-inch` steel ball dropped from `50 inches`) after edging ([eCFR](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-H/part-801/subpart-H/section-801.410)). Plastic/polycarbonate lenses are batch-tested by the manufacturer in uncut/finished form, **provided** edging/thinning does not compromise minimum thickness below impact-resistant thresholds (a known risk if re-edging or grooving unknown-thickness used lenses!).
2. **Prescription Validity & Dispensing Laws:**
   - Many US states and countries regulate who may dispense prescription eyewear, require a valid non-expired Rx from a licensed practitioner, or classify finished prescription spectacles as Class I medical devices (US FDA / EU MDR).
   - **Architectural consequence:** REV PROJ should operate either as a **software matching & routing platform connecting buyers to licensed optical labs/opticians for fulfillment**, rather than acting as an unlicensed direct-to-consumer medical device manufacturer.
