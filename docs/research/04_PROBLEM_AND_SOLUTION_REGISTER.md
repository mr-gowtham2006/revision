# 04 — Problem and Solution Register

Every problem below follows the mandatory 10-point engineering format and reflects both initial implementation challenges and production-scaling risks.

---

## P-01: Unknown Optical Center (`OC`) & Cylinder Axis Orientation on Loose Lenses

1. **Problem Description:** A loose, previously edged lens has no visible frame reference line (`180°` horizontal datum). Without knowing the exact `(x_OC, y_OC)` coordinates and `0°/180°` axis orientation relative to the lens perimeter, neither cylinder axis alignment nor horizontal/vertical decentration can be computed.
2. **Why It Occurs:** Standard lenses lack human-readable `OC` crosshairs or `180°` markings unless spotted on a focimeter (`ISO 8598-1`). Consumers selling loose lenses cannot locate the `OC`.
3. **Real-World Impact:** Mounting a lens with unknown `OC` or `180°` line induces prismatic imbalance (diplopia, asthenopia) and cylinder axis error (`>±2°–14°`), failing `ISO 21987:2017` / `ANSI Z80.1-2025`.
4. **Supporting Evidence:** `ISO 8598-1:2014` specifies spotting the optical center and horizontal axis reference via a focimeter marking assembly; `Eyecare Business` ("Fix and Fit") emphasizes drawing the `180°` line *before* unmounting or re-edging.
5. **Possible Solutions:**
   - **Sol A:** Require seller to submit original frame + lenses, or have partner optician spot `(OC, 180°)` on a focimeter before listing.
   - **Sol B:** Accept unspotted seller intake photos (`OC` assumed unknown or estimated near boxed center), mark as `UNVERIFIED_GEOMETRY`, and resolve exact `(OC, 180°)` at the mandatory Lab QC Intake Gate before buyer shipment/edging.
   - **Sol C:** Use smartphone optical grid distortion (deflectometry/moiré) to estimate `OC`.
6. **Comparison:** Sol A creates high seller friction; Sol C is unproven for arbitrary home lighting and fails on low powers (`< ±1.00 D`); Sol B decouples consumer listing from lab precision while preserving safety.
7. **Recommended Solution:** **Hybrid Sol A + Sol B.** Allow optician/hub sellers to upload focimeter-spotted photos (`3-dot` horizontal `180°` spotting on a calibrated mat) or `.oma` traces directly (`PRE_VERIFIED_SPOT`), while consumer listings enter a `PENDING_LAB_SPOT` state where final geometric fit is confirmed only after physical focimeter spotting at a partner hub.
8. **Implementation Requirements:** Data schema storing `oc_x_mm`, `oc_y_mm`, `axis_ref_deg`, and `oc_confidence` (`MEASURED_FOCIMETER` vs `ESTIMATED`); UI warnings when `oc_confidence != MEASURED_FOCIMETER`.
9. **Limitations & Risks:** An unspotted consumer lens may look like a match under assumed center `OC`, then fail geometric fit after lab spotting reveals an extreme prior decentration. Mitigation: reserve conservative `±5 mm` uncertainty buffer during pre-lab estimation.
10. **Testing:** Unit tests comparing geometric containment pass/fail when `OC` is shifted across `[-8 mm, +8 mm]`; regression test ensuring `ESTIMATED` lenses cannot trigger automated edging dispatch without lab spotting override.

---

## P-02: Combined Measurement & Edging Tolerance Stacking Exceeding ISO/ANSI Limits

1. **Problem Description:** A used lens is measured once (focimeter reading `M_in`), matched against a buyer Rx (`R_buy`), and optionally re-edged (`E_rot`, `E_pos`). Individual errors can accumulate past `ISO 21987:2017` / `ANSI Z80.1-2025`.
2. **Why It Occurs:** Even compliant `ISO 8598-1` focimeters have finite repeatability (`±0.03–0.06 D`), and edging chuck blocking introduces `±1°–2°` rotational error and `±0.5 mm` centration drift.
3. **Real-World Impact:** A lens sitting at the edge of tolerance (e.g., buyer Rx `-2.00 -1.50 x 090`, lens measured `-2.12 -1.37 x 093`) looks "within tolerance" individually, yet after `+1.5°` edging rotation ends up at `094.5°` (`Δθ = 4.5° > ±3°` limit) and fails final QC!
4. **Supporting Evidence:** `ANSI Z80.1-2015/2025` explicitly cautions users to *"take into account the measurement capability of the devices (and methodology) when applying tolerances"*. `ISO 21987:2017` Note 1 widens mounted axis tolerances over `ISO 8980-1` specifically to absorb mounting tolerance.
5. **Possible Solutions:**
   - **Sol A:** Use raw `ISO 21987` limits directly in matching.
   - **Sol B:** Apply a **Guard-Banded Matching Tolerance** (`T_match = T_standard - U_budget`), reserving margin for blocking/edging and focimeter repeatability.
6. **Comparison:** Sol A causes high post-edging QC rejection rates; Sol B slightly narrows initial candidate pool while maximizing final pass rate.
7. **Recommended Solution:** **Sol B (Two-Tier Guard-Banding):**
   - `Direct-Fit` (no re-edging): reserve focimeter repeatability buffer (`±0.03 D` power, `±0.5°` axis).
   - `Re-Edge Fit`: reserve blocking/edging buffer (`±1.5°` axis, `±0.5 mm` OC shift) on top of focimeter repeatability.
8. **Implementation Requirements:** Configurable tolerance budget constants in the matching engine (`direct_fit_guard` vs `re_edge_guard`), plus explicit display of `remaining_margin` in the match report.
9. **Limitations & Risks:** Slightly reduces match recall on high-cylinder (`>1.50 DC`) lenses.
10. **Testing:** Monte Carlo simulation injecting realistic focimeter noise (`σ = 0.03 D`, `σ_axis = 0.5°`) and edger blocking noise (`σ_rot = 1.0°`, `σ_pos = 0.4 mm`) to verify `< 1%` post-edging ISO/ANSI failure rate.

---

## P-03: Perspective & Parallax Distortion in Consumer Lens Photos

1. **Problem Description:** Extracting a 2D lens silhouette from a handheld smartphone photo suffers from perspective skew, radial lens distortion, and vertical parallax (the curved lens meniscus edge sits `2–6 mm` above the table surface).
2. **Why It Occurs:** A curved ophthalmic lens is non-planar; edges sit off the `Z=0` table plane, and tilted camera axes distort circularity (`visioncore` notes `1–3%` naive error and `several percent` magnification error per few mm of standoff).
3. **Real-World Impact:** A `1.5 mm` measurement overestimate makes the system predict a frame will fit inside a loose lens when the physical edger runs off the edge ("cut-out" failure).
4. **Supporting Evidence:** `visioncore` documentation; `Practical-CV` guidelines; `OpenCV` planar homography constraints (`Z == 0`).
5. **Possible Solutions:**
   - **Sol A:** Printable PDF **Calibration Mat** (`4 ArUco markers` around a `100×100 mm` lens placement zone + perpendicularity indicator) + homography warp + concave-side-down placement rule (minimizes edge elevation `Z`).
   - **Sol B:** Allow manual ruler/caliper input `(A_lens, B_lens)` without contour extraction.
   - **Sol C:** Use optical tracer `.oma` files whenever available.
6. **Comparison:** Sol B cannot capture irregular shapes (aviator/cat-eye); Sol C is exact (`0.05 mm`) but unavailable to consumers; Sol A brings consumer accuracy close to `±0.5 mm` at zero hardware cost.
7. **Recommended Solution:** **Sol C (priority) + Sol A (consumer intake with `1.5–2.0 mm` safety erosion buffer).** Require concave face down on an ArUco mat with camera-tilt check (homography condition number / corner aspect check).
8. **Implementation Requirements:** Printable PDF generator (A4/Letter with 1:1 scale check bar), OpenCV `aruco` + `findHomography` + silhouette segmentation service, and automatic uncertainty margin `δ_photo = 2.0 mm` (vs `δ_oma = 1.0 mm`).
9. **Limitations & Risks:** Transparent lenses on white paper have low edge contrast. Mitigation: print a high-contrast dark/patterned center background inside the ArUco mat so lens refraction/rim edge stands out clearly.
10. **Testing:** Benchmark photo pipeline against ground-truth `.oma` tracer contours across 30+ lenses of varying powers (`-8 D` to `+6 D`) and materials; verify `99%` containment safety with `δ_photo`.

---

## P-04: Edge Bevel, Groove, Drill-Hole & Base-Curve Incompatibilities

1. **Problem Description:** Even when a target frame fits inside a loose lens's 2D `(x, y)` contour, physical mounting fails if edge bevels, grooves, drill holes, thickness, or front base curves are incompatible.
2. **Why It Occurs:** Full-rim frames need a V-bevel; semi-rimless frames need a recessed groove (`≥ 1.8–2.2 mm` edge thickness); rimless drill-mounts have pre-drilled holes; wrap frames (`6–8 base`) clash with flat (`2–4 base`) lenses.
3. **Real-World Impact:** Lenses pop out of frames, AR coatings craze under eyewire stress (`2020 Magazine`), or lenses shatter at old drill holes.
4. **Supporting Evidence:** `2020 Magazine` ("Lenses Under Pressure", "Optical Bliss"), `Vision Expo 2024` (`±1.0 D` base curve rule), `Opterio` edger specifications.
5. **Possible Solutions:**
   - **Sol A:** Ignore edge profile and let the lab figure it out.
   - **Sol B:** Encode a deterministic **Edge & Base-Curve Compatibility Matrix** and **Hole-Exclusion Polygon** (`drill_holes` masked out of usable lens area).
6. **Comparison:** Sol A leads to costly lab cancellations; Sol B rejects impossible jobs instantaneously before checkout.
7. **Recommended Solution:** **Sol B.** Model edge type compatibility (`direct` vs `re-edge` minimum radial trim), subtract `3 mm` safety buffers around existing drill holes from `Ω_lens`, and enforce `|BC_lens - FCRV_frame| ≤ 1.0 D` (warning/reject outside range).
8. **Implementation Requirements:** Structured `edge_type`, `min_edge_thickness_mm`, `base_curve_d`, and `drill_holes[]` fields in the lens model; compatibility rule matrix in the matching engine.
9. **Limitations & Risks:** Consumer sellers rarely know base curve or exact edge thickness. Mitigation: infer approximate `base_curve_d` from power/material heuristics only as a *soft advisory*, and measure with a Geneva lens clock at Lab Intake QC.
10. **Testing:** Rule-table unit tests covering all `4 × 4` edge-type transitions (`full_rim`, `semi_rimless`, `rimless_drill`, `uncut`) and drill-hole intersection checks.

---

## P-05: Unfavorable Unit Economics on Commodity Single-Vision Lenses

1. **Problem Description:** Re-edging, shipping, and professionally verifying a low-power CR-39 used lens costs more than buying a brand-new stock single-vision lens (`$3–$7.10/pair` wholesale).
2. **Why It Occurs:** Mass-produced prefinished stock SV blanks benefit from industrial scale, whereas used lenses incur manual intake inspection, focimetry, shipping, and custom re-edging labor (`$7.50–$25+`).
3. **Real-World Impact:** Buyers reject the platform if used lenses cost as much or more than new lenses, mirroring the failure mode documented by Wilson et al. (2012).
4. **Supporting Evidence:** `Visionix (2025)`, `Sweep Optical (2023)`, `Wilson et al. (2012)`.
5. **Possible Solutions:**
   - **Sol A:** Open marketplace for all lenses regardless of cost.
   - **Sol B:** Focus on **Direct-Fit matches**, **Specialty/High-Index/High-Power/Sun lenses**, **Surplus/Cancelled-Order stock**, and display a transparent **Value Benchmark Indicator**.
6. **Comparison:** Sol B aligns the platform with real economic savings and prevents buyer disappointment.
7. **Recommended Solution:** **Sol B.** Allow any valid SV lens, but compute an **Economic Value Tier** (`HIGH_SAVINGS`, `MODERATE_SAVINGS`, `LOW_VALUE_VS_NEW_STOCK`) and prioritize high-value specialty / direct-fit matches.
8. **Implementation Requirements:** Reference new-lens price benchmark table (by material, coatings, and Rx tier) integrated into match ranking and UI badges.
9. **Limitations & Risks:** Regional wholesale/retail price variation. Mitigation: allow localized benchmark configuration.
10. **Testing:** Integration tests verifying low-power CR-39 re-edge matches display the transparent cost comparison notice.

---

## P-06: Smartphone Lensometry & CV Defect Inspection Reliability Gap

1. **Problem Description:** Consumer smartphone lensometers and deep-learning scratch detectors fail to meet `ISO 21987` / `ANSI Z80.1` accuracy and suffer false negatives under household lighting glare.
2. **Why It Occurs:** `IOVS (2024)` and `PolyU (2025)` report `0.18–0.29 D` mean differences and only `68–81%` within `±0.25 D`—well outside `±0.12–0.13 D` dispensing tolerances. `arXiv:2502.07592` highlights strict lighting control needed for optical scratch detection.
3. **Real-World Impact:** Relying on CV/phone readings to approve prescriptions risks dispensing wrong powers, missed micro-crazing, or hairline edge fractures.
4. **Supporting Evidence:** `IOVS 2024`, `PolyU 2025`, `Optics Express 2025`, `Roboflow` dataset benchmarks.
5. **Possible Solutions:**
   - **Sol A:** Certify listings via AI/smartphone app alone.
   - **Sol B:** Restrict CV/ML strictly to **Intake Triage** (photo quality gate, coarse shape extraction, gross scratch/crack rejection) and enforce **ISO 8598-1 Focimetry + Human Optical Inspection** as a mandatory fulfillment gate.
6. **Recommended Solution:** **Sol B.** Hard architectural separation between `PRE_SCREENED` and `LAB_VERIFIED_FOCIMETRY`.
7. **Implementation Requirements:** RBAC-enforced state machine where only authenticated `VERIFIER_OPTICIAN` / `PARTNER_LAB` accounts can transition a lens to `LAB_VERIFIED`.
8. **Limitations & Risks:** Adds fulfillment latency (`1–3 days` at hub/lab) and verification cost. Mitigation: batch verification for optician-partner surplus inventories.
9. **Testing:** Security & state-machine tests confirming no buyer order can enter `READY_TO_SHIP` or `EDGING_APPROVED` without a signed `LabVerificationRecord`.

---

## P-07: Frame Catalog Fragmentation & Missing `.oma` Trace Data

1. **Problem Description:** Retailers publish `A`, `B`, `DBL`, and `ED`, but rarely publish the exact 2D rim shape contour needed to guarantee a non-rectangular frame fits inside a used lens.
2. **Why It Occurs:** `.oma` / `.vca` traces are commercial assets (e.g., FramesData Tracing Points requires paid enterprise licensing) or live locally on optician tracer machines.
3. **Real-World Impact:** Without a 2D contour, the matching engine cannot safely verify corner clearance on cat-eye, aviator, or rounded frames.
4. **Supporting Evidence:** `Frames Data API` docs; `NrivYuki/vca-shape-maker` (notes photo-generated shapes cannot replace physical tracers without verification).
5. **Possible Solutions:**
   - **Sol A:** License `FramesData` + Tracing Points immediately (high upfront commercial cost).
   - **Sol B:** Build a **Three-Tier Frame Geometry System**: (1) Exact `.oma`/`.vca` traces (from partner labs/open traces), (2) Calibrated front-photo/demo-lens traces (extracted via ArUco mat), and (3) Parametric conservative envelope `(A, B, DBL, ED)` marked `TRACE_VERIFICATION_REQUIRED`.
6. **Comparison:** Sol B enables immediate MVP launch with zero licensing lock-in while cleanly upgrading to `FramesData` or partner tracer uploads as volume grows.
7. **Recommended Solution:** **Sol B** with strict provenance tracking (`EXACT_OMA_TRACE`, `CALIBRATED_PHOTO_TRACE`, `PARAMETRIC_ENVELOPE`).
8. **Implementation Requirements:** `FrameGeometry` table supporting `source_type`, normalized polygon coordinates, and conservative fallback bounding-shape generation (`rounded-rectangle / superellipse` fitted to `A, B, ED`).
9. **Limitations & Risks:** Parametric envelope over-rejects tight fits or requires physical frame trace check at lab before cutting.
10. **Testing:** Compare parametric envelope pass/fail against real `.oma` shapes across 20 standard frame silhouettes (round, square, aviator, cat-eye).

---

## P-08: Unreported Aspheric / Atoric / Freeform Single-Vision Designs

1. **Problem Description:** Modern high-index or digitally surfaced single-vision lenses (`freeform SV`) have localized power corrections tuned to a specific fitting height, vertex distance, and pantoscopic tilt. Rotating or heavily decentering them degrades peripheral optics.
2. **Why It Occurs:** Unlike spherical SV lenses, freeform SV lenses are position-specific; visually they look identical to standard SV lenses unless micro-engravings are checked or `OC` vs `PRP` is measured.
3. **Real-World Impact:** Buyer experiences swim/distortion despite accurate `OC` focimeter reading (`ISO 21987` separates position-specific SV lenses in 5.3.6).
4. **Supporting Evidence:** `ISO 21987:2017` Section 5.3.5 vs 5.3.6 explicitly distinguishes *"position-specific single-vision lenses"* from standard SV lenses.
5. **Possible Solutions:**
   - **Sol A:** Treat all SV lenses as rotationally invariant.
   - **Sol B:** Add an intake check (`has_laser_engravings` / `is_freeform_sv`), restrict rotation on flagged lenses to `±5°` (no `180°` flip!), and verify off-axis power stability at Lab QC if suspected.
6. **Recommended Solution:** **Sol B.**
7. **Implementation Requirements:** `lens_design_type` enum (`STANDARD_SV`, `ASPHERIC_SV`, `FREEFORM_POSITION_SPECIFIC_SV`, `UNKNOWN`) + rotation constraint lock (`allow_180_flip = false` for non-standard SV).
8. **Limitations & Risks:** Sellers won't know design type; lab verifier must inspect for temporal/nasal laser engravings.
9. **Testing:** Matching unit tests confirming `FREEFORM_POSITION_SPECIFIC_SV` rejects `180°` lens flip even when cylinder is zero.

---

## P-09: Regulatory & Medical-Device Liability Exposure (Scaling Risk)

1. **Problem Description:** Reselling and re-edging prescription lenses touches regulated medical-device rules (`21 CFR 801.410` drop-ball impact testing, state opticianry/dispensing laws, Rx expiration rules, EU MDR).
2. **Why It Occurs:** Prescription spectacles are Class I medical devices in major jurisdictions; re-processed used lenses carry unknown age/impact degradation (especially glass or thinned polycarbonate).
3. **Real-World Impact:** Platform shutdown, regulatory fines, or injury liability if a brittle/aged lens shatters in a buyer's frame.
4. **Supporting Evidence:** `21 CFR 801.410`; FDA Guidance on Impact-Resistant Lenses.
5. **Possible Solutions:**
   - **Sol A:** Peer-to-peer unverified shipping directly from seller to buyer.
   - **Sol B:** Platform acts as matching/workflow software; **exclude mineral glass lenses**, enforce valid buyer Rx upload/verification where required, and route fulfillment through **licensed partner optical labs** carrying professional liability & `ISO 21987 / ANSI Z80.1` final sign-off.
6. **Recommended Solution:** **Sol B.**
7. **Implementation Requirements:** Material exclusion policy (`GLASS` blocked by default), Rx verification gate, partner-lab fulfillment workflow, and clear legal terms distinguishing software matching from clinical dispensing.
8. **Limitations & Risks:** Partner lab onboarding needed before commercial launch.
9. **Testing:** Compliance checklist audit + order state-machine enforcement tests.

---

## P-10: Cold-Start Liquidity & Asymmetric Inventory Sparsity (Scaling Risk)

1. **Problem Description:** With thousands of `(SPH, CYL, AXIS)` combinations across two eyes, a pure consumer-to-consumer marketplace will suffer near-zero match rates at launch.
2. **Why It Occurs:** Even with `1,854` donated pairs, the 2014 study only matched `14.5%` of prescriptions. Loose single-vision decoupling helps dramatically, but early C2C supply will still be sparse in rare powers/axes.
3. **Real-World Impact:** Buyers search, find 0 matches, and churn permanently.
4. **Supporting Evidence:** `Clin Exp Optom (2014)` (`29/200` match rate); combinatorial grid of `~40 SPH steps × 16 CYL steps × 180 AXIS steps`.
5. **Possible Solutions:**
   - **Sol A:** Launch with C2C consumer uploads only.
   - **Sol B:** Seed launch inventory via **Optician / Optical Lab Partnerships** (cancelled jobs, uncut surplus stock, sample/demo Rx inventory, charity optical caches) + **Near-Match / Watchlist Alerts** + **Sphere/Axis Equivalence Expansion** (showing exact tolerances and cylindrical rotation opportunities).
6. **Recommended Solution:** **Sol B.** Bulk CSV/`.oma` importer for partner labs provides immediate, pre-verified inventory density.
7. **Implementation Requirements:** Lab bulk-import API/CSV tool, buyer Rx watchlist notifications, and fast SQL/vector pre-indexing.
8. **Limitations & Risks:** Requires B2B outreach to optical labs/practices.
9. **Testing:** Simulate match-rate curves across `500`, `2,000`, and `10,000` seeded loose lenses against `1,000` synthetic realistic prescriptions.

---

## P-11: Coating Degradation, UV Brittleness & Hydrophobic Slippage During Re-Edging

1. **Problem Description:** Aged plastic/polycarbonate lenses can have brittle/peeling AR coatings, or ultra-slick hydrophobic topcoats that cause edger chucks to slip off-axis (`axis drift`) during re-edging.
2. **Why It Occurs:** Hydrophobic/oleophobic coatings require special non-slip edging pads; degraded coatings delaminate under chuck pressure (`2020 Magazine`).
3. **Real-World Impact:** Ruined lens during edging or `>±3°` off-axis mounting.
4. **Supporting Evidence:** `2020 Magazine` ("Covalent bonding / lens blocking during edging"); lab edger SOPs.
5. **Possible Solutions:** Intake checklist for coating condition (`AR_INTACT`, `AR_CRAZED`, `NO_COATING`) + automatic rejection of crazed/peeling AR coatings + lab edger SOP requiring anti-slip blocking pads.
6. **Recommended Solution:** Reject `AR_CRAZED` / `DELAMINATING` lenses at intake; enforce non-slip pad checklist in lab SOP.
7. **Implementation Requirements:** Coating condition enum and Lab QC defect rejection codes.
8. **Limitations & Risks:** Subjective photo assessment of fine crazing; requires physical oblique-light inspection at lab.
9. **Testing:** Defect classification test cases & mandatory lab inspection form validation.

---

## P-12: Buyer PD & Frame-Fit Errors (Self-Measurement Drift)

1. **Problem Description:** Buyers entering self-measured ruler PD (`±2–4 mm` error) or missing monocular PD/fitting height can cause unacceptable horizontal prism imbalance on higher powers (`>|2.75| D`).
2. **Why It Occurs:** Facial asymmetry (`2–3 mm` monocular PD difference) is common; binocular PD alone divides evenly and misaligns `OC`.
3. **Real-World Impact:** Eyestrain or failure of `ANSI Z80.1` horizontal prism imbalance (`0.67 Δ`).
4. **Supporting Evidence:** `ANSI Z80.1-2025` / `ISO 21987:2017` prism imbalance rules (`0.67 Δ` up to `±2.75 D`; `2.5 mm` PD tolerance above `±2.75 D`).
5. **Possible Solutions:** Compute maximum permissible PD uncertainty from buyer's `SPH/CYL` power via Prentice's rule; require monocular PD (or verified clinic PD) when `|F_max| > 2.75 D`.
6. **Recommended Solution:** Power-adaptive PD requirement + explicit warning in match explanation when `PD_confidence == SELF_ESTIMATED`.
7. **Implementation Requirements:** Adaptive buyer input validation and Prentice-based PD sensitivity indicator.
8. **Limitations & Risks:** Some prescriptions omit PD (not mandated in all jurisdictions).
9. **Testing:** Unit tests verifying stricter PD warnings/requirements trigger automatically at `|SPH| > 2.75 D`.
