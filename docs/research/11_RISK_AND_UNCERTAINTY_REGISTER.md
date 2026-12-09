# 11 — Risk and Uncertainty Register

This register explicitly separates **evidence-backed risks** from **unresolved unknowns** requiring empirical testing or stakeholder decisions.

---

## 1. Evidence Confidence Matrix

| Technical Area | Confidence Level | Evidence Basis | What Still Needs Physical Validation |
| :--- | :--- | :--- | :--- |
| **Optical Power & Prism Math** | **High** | Verified `ISO 21987:2017`, `ANSI Z80.1-2025`, textbook power-vector & matrix optics. | Edge-case tolerance alignment across regional regulations. |
| **2D Polygon Containment (`OMA` traces)** | **High** | `DCS v3.14` standard + mature `Shapely`/`Clipper2` geometry. | Empirical safety buffer `δ_oma` (`1.0 mm` vs `1.5 mm`) on actual lab edgers. |
| **Smartphone ArUco Contour Accuracy** | **Medium** | `visioncore`/`OpenCV` homography benchmarks (`1–3%` naive; better with ArUco). | Parallax error caused by steep `+6 D` meniscus lens edge elevation above table mat. |
| **Smartphone Focimetry / CV Defect Detection** | **High (that it CANNOT replace labs)** | `IOVS 2024`, `PolyU 2025`, `Optics Express 2025` prove home smartphone tools fail `±0.13 D` tolerances. | Tuning home photo glare/crack rejection thresholds without excessive false rejects. |
| **Unit Economics (Used vs. New)** | **Medium-High** | `Visionix 2025` (`$7.10/pair` new stock) & lab fee lists (`$7.50–$25+` edging). | Actual shipping + partner lab QC pricing negotiated for REV PROJ pilot. |
| **Marketplace Supply Liquidity** | **Medium (Risky if C2C-only)** | `2014` recycled pair study (`14.5%` hit rate on 1,854 pairs). | Actual match rate curve for **decoupled loose lenses** on a realistic `1,000`-lens inventory. |

---

## 2. Top Residual Risks & Mitigations

| ID | Risk | Severity | Likelihood | Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | **Post-intake OC shift invalidates match:** Unspotted consumer lens turns out to have extreme original decentration when spotted at lab, failing frame fit. | High | Medium | Warn buyers when `oc_confidence == ESTIMATED`; apply conservative `±5 mm` OC uncertainty or prioritize pre-spotted lab surplus inventory. |
| **RSK-02** | **Economic non-viability on low-power lenses:** Shipping + lab focimetry + edging exceeds cost of new online glasses. | High | High (for basic CR-39) | Position around direct-fit swaps, high-index/specialty/high-Rx lenses, and partner surplus; show transparent new-lens price comparison. |
| **RSK-03** | **Hidden micro-crazing / coating peeling under edger clamp:** Aged lenses pass photo check but craze/slip during re-edging. | Medium | Medium | Reject lenses over unknown age with suspicious glare/micro-wear at lab intake; use non-slip edging pads; keep replacement reserve/refund policy. |
| **RSK-04** | **Regulatory classification / dispensing liability:** Jurisdiction treats marketplace as an unlicensed medical device dispenser. | High | Medium | Exclude mineral glass (`21 CFR 801.410`), require valid Rx verification, route all physical inspection/edging/dispensing through licensed optical partners. |
| **RSK-05** | **Cold-start zero-match churn:** Buyers submit Rx and get 0 matches early on. | High | High (without seeding) | Seed launch inventory from partner optical labs (cancelled orders / uncut stock / charity surplus) + Rx watchlist alerts. |

---

## 3. Open Uncertainties Requiring Stakeholder Decision

1. **Supply Model Balance:** Pure C2C consumer loose lenses vs. B2B/Lab surplus + C2C hybrid?
2. **Complete Used Spectacles Scope:** Excluded in Phase 1, accepted only to harvest loose lenses + frame separately, or supported as intact direct-wear pairs?
3. **Target Launch Jurisdiction & Legal Posture:** US (`ANSI Z80.1-2025`, `21 CFR 801.410`, state Rx laws) vs. EU/UK/India/Global (`ISO 21987:2017`)?
4. **Fulfillment Topology:** Centralized partner QC hub (seller -> hub -> buyer) vs. distributed local optician network vs. seller pre-verified drop-off?
5. **Frame Catalog Strategy:** Curated starter `.oma` trace library (`50–200` frames) vs. immediate commercial `FramesData` license?
