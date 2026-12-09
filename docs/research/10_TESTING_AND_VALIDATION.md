# 10 — Testing and Validation Strategy

Because REV PROJ handles optical prescriptions and physical lens cutting, software unit tests alone are insufficient. Validation requires **four distinct layers**: mathematical, geometric/computational, system/security, and physical optical bench validation.

---

## Layer 1: Mathematical & Optical Standard Verification (`rev_optics`)
- **Prescription Transposition & Power Vector Invariants:**
  - Property-based testing (`Hypothesis`) verifying `transpose(transpose(rx)) == rx`, matrix trace/determinant invariance under transposition, and `180°/0°` axis wrap-around continuity (`179°` vs `1°` must yield `Δθ = 2°`, not `178°`).
- **Standard Table Golden Vectors:**
  - Explicit test vectors for every boundary row of `ISO 21987:2017` Tables 1, 3, 5 and `ANSI Z80.1-2025` (e.g., `-6.50 D` vs `-6.75 D`, `0.25 DC` vs `0.50 DC` vs `1.50 DC` axis thresholds, `±0.33 Δ` vertical prism imbalance).
- **Oblique Cylinder Prism Validation:**
  - Verify `2×2` power matrix Prentice rule against analytical meridian decomposition for `45°` and `135°` cylinders (`-4.00 -2.00 x 045` shifted `2 mm` horizontally & `1 mm` vertically).

## Layer 2: Geometric & Computational Nesting Validation
- **Known-Shape Analytical Oracles:**
  - Circle-in-circle (`70 mm` uncut blank vs `50 mm` circular frame with known `OC` decentration) verified against analytical Minimum Blank Size (`MBS = ED + 2*dec + 2 mm`).
  - Rectangle-in-rectangle under `0°`, `90°`, and `±5°` rotation.
- **VCA / OMA Round-Trip & Symmetry Tests:**
  - Parse sample `.oma`/`.vca` files (`360`, `400`, `1000` points), mirror `R` to `L`, verify `A`, `B`, `ED` match reference values within `±0.05 mm`.
- **Monte Carlo Tolerance-Stacking Simulation:**
  - Inject realistic noise (`σ_focimeter = 0.03 D`, `σ_axis = 0.5°`, `σ_edging_rot = 1.0°`, `σ_pos = 0.4 mm`) across `10,000` simulated jobs to verify Guard-Banding holds post-edging `ISO 21987` rejection rate `< 1%`.
- **Adversarial Geometry Cases:**
  - Existing drill holes intersecting target frame perimeter; `FREEFORM_SV` refusing `180°` flip; concave/non-convex aviator shapes; `OC` near lens edge.

## Layer 3: CV Photo Rectification & System Security Tests
- **ArUco Calibration Benchmark:**
  - Photograph `20+` physical lenses (or precision 3D-printed/laser-cut acrylic templates of known CAD dimensions) at `0°`, `5°`, and `15°` camera tilt on the ArUco mat; verify measured `A, B, ED` error stays within `±1.0 mm` (so `δ_photo = 2.0 mm` remains strictly conservative).
- **State Machine & RBAC Enforcement:**
  - Automated API tests verifying:
    - Seller/Buyer accounts **cannot** set `LAB_VERIFIED_FOCIMETRY`.
    - Simultaneous checkout requests on the same `lens_id` succeed for **exactly one** buyer (`409 Conflict` for the second).
    - No edging ticket can be generated if lab intake focimetry changes `(SPH, CYL, AXIS, OC)` out of match bounds.
- **Performance Benchmark:**
  - Synthetic dataset of `10,000` active lenses + `500` traced frames: p95 match query latency `< 500 ms`.

## Layer 4: Physical Optical Bench & Partner Lab Validation (Pre-Launch Gate)
- **Blind Focimetry Agreement:**
  - Run `25` real donated/used single-vision lenses through consumer ArUco photo intake -> Lab `ISO 8598-1` focimeter inspection. Measure discrepancy rates on power, axis, `OC` offset, base curve, and hidden crazing/scratches.
- **End-to-End Physical Re-Edging Trial:**
  - Select `10` software-approved `(OD, OS, Frame)` matches (mix of Direct-Fit and Re-Edge across CR-39, Polycarbonate, and High-Index 1.67). Have a licensed lab execute mounting/edging and inspect mounted output on an `ISO 8598-1` focimeter against `ISO 21987:2017` and `ANSI Z80.1-2025`.
  - **Pass Criterion:** `10/10` physical pairs pass mounted optical tolerances without breakage, delamination, or crazing before opening real-buyer orders.
