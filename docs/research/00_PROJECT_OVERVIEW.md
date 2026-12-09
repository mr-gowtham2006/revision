# 00 — REV PROJ Project Overview

**Document Status:** Phase A — Independent Research, Feasibility & Implementation Planning  
**Date:** 2026-12-09  
**Workspace Status:** Greenfield (`C:\Users\Admin\.gemini\antigravity\scratch\REV-PROJ`) — no pre-existing application code or repository exists.

---

## 1. Executive Summary

**REV PROJ** is a proposed software platform and technical matching marketplace connecting **previously used (and surplus/cancelled-order) loose prescription ophthalmic lenses** with **buyers** and **physically compatible spectacle frames**.

Independent technical, optical, economic, and regulatory research conducted in Phase A confirms:
1. **Optical & Geometric Feasibility:** Deterministic ophthalmic optics (ANSI Z80.1-2025, ISO 21987:2017, ISO 8624:2020, VCA/OMA DCS v3.14) and 2D computational geometry (polygon containment with bounded translation and rotation) make lens-to-prescription and lens-to-frame matching **mathematically solvable and verifiable** for **conventional single-vision (SV) lenses** (`CONFIRMED`).
2. **Economic & Practical Reality Check:** Re-edging basic low-power CR-39 stock single-vision lenses is often **not** cost-competitive against new wholesale stock blanks (`$3–$7.10/pair` wholesale for prefinished SV stock vs `$7.50–$25+` lab edging + shipping + focimetry verification). REV PROJ's highest real-world viability lies in:
   - **High-value specialty SV lenses** (high-index 1.67/1.74, photochromic, polarized Rx, high powers `>|6.00| D` or `>|2.00| DC`, where new surfaced lenses cost `$75–$200+` wholesale/retail),
   - **Direct-fit (drop-in) frame matching** (zero re-edging cost), and
   - **Optician/lab-intermediated hubs** handling surplus, cancelled-order, or donated loose lenses alongside consumer listings (`PROPOSED`).
3. **Safety Boundary:** Smartphone camera lensometers and computer-vision defect detectors are **not accurate enough** to satisfy ISO 21987 / ANSI Z80.1 tolerances on their own. **Professional ISO 8598-1 focimetry verification** and physical inspection must remain a hard safety gate before dispensing (`CONFIRMED`).

---

## 2. Core Problem Statement

### Why Traditional Recycled Spectacles Fail
Peer-reviewed optometry studies (Wilson et al., 2012; Ramke et al., 2006; *Clin Exp Optom*, 2014) and the IAPB Position Paper (2020) establish that traditional donated **complete pairs** fail at scale:
- Only **7% to 14.5%** of donated complete spectacles match recipients or are usable (`7%` usable in Wilson et al., 2012; `13%` satisfactory in Ramke et al., 2006; `14.5%` matched `29/200` Rx in 2014).
- Why? A complete pair couples **Right Lens Rx + Left Lens Rx + Anisometropia + Axis + PD + Frame Size/Style** into one rigid unit.

### How REV PROJ Reframed the Problem
By decoupling **individual loose lenses (OD / OS independently)** from **target frames**:
- A buyer's right eye and left eye can be matched independently across the entire lens inventory (removing the anisometropia/pair-matching bottleneck).
- A lens's optical center (`OC`) and cylinder axis (`θ`) can be aligned to a compatible frame either via **direct-fit** (identical/matching rim aperture) or **re-edging** (cutting a smaller frame aperture out of the existing lens silhouette).
- However, decoupling introduces strict **geometric, edge-bevel, base-curve, coating-integrity, and verification** constraints that must be modeled deterministically.

---

## 3. Initial Scope Recommendation

| Dimension | Status | Decision / Recommendation |
| :--- | :--- | :--- |
| **Lens Category** | **CONFIRMED** | Conventional **Single-Vision (SV)** lenses only (spherical & sphero-cylindrical). Exclude progressives (PALs), bifocals/trifocals, and prism-ground specialty lenses in Phase 1. |
| **Primary Supply Unit** | **CONFIRMED** | Individual loose lenses (with optional matching pair grouping when both OD & OS come from the same donor pair). |
| **Complete Used Spectacles** | **UNRESOLVED** | Investigate as optional secondary listing mode (either broken down into two loose lenses + frame, or sold intact when frame+Rx+PD match). Requires user decision. |
| **Verification Model** | **PROPOSED** | Two-tier model: Seller/CV preliminary intake -> **Mandatory Professional Focimetry & Physical QC Gate** (partner optician/lab or certified hub) before buyer fulfillment. |
| **Explainability** | **CONFIRMED** | Deterministic, human-readable pass/fail and margin breakdown per optical & geometric criterion—never an opaque "% match" score. |

---

## 4. Document Map

See [HANDOFF.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/HANDOFF.md) for the live status index and pending decisions, and [SOURCES.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/SOURCES.md) for the complete research ledger.

| File | Scope |
| :--- | :--- |
| [01_REQUIREMENTS.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/01_REQUIREMENTS.md) | Confirmed, proposed, and unresolved functional, optical, safety, and non-functional requirements |
| [02_EXISTING_SOLUTIONS.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/02_EXISTING_SOLUTIONS.md) | Analysis of recycled eyewear studies, relensing services, frame databases, and open-source tools |
| [03_TECHNICAL_RESEARCH.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/03_TECHNICAL_RESEARCH.md) | Findings across optical standards, lens geometry, re-edging physics, CV/ML, and regulations |
| [04_PROBLEM_AND_SOLUTION_REGISTER.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/04_PROBLEM_AND_SOLUTION_REGISTER.md) | 10-point engineering breakdown of 12 critical real-world & scaling problems |
| [05_FEATURE_PROPOSALS.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/05_FEATURE_PROPOSALS.md) | Categorized feature backlog (MVP, Recommended, Advanced, Future) |
| [06_APPROACH_COMPARISON.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/06_APPROACH_COMPARISON.md) | Trade-off comparisons across matching, tracing, inspection, and verification architectures |
| [07_SYSTEM_ARCHITECTURE.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/07_SYSTEM_ARCHITECTURE.md) | Recommended system architecture, data model, APIs, and workflow diagrams |
| [08_OPTICAL_AND_GEOMETRIC_SPECIFICATIONS.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/08_OPTICAL_AND_GEOMETRIC_SPECIFICATIONS.md) | Formal equations, standard tolerance tables, power matrices, and polygon containment specs |
| [09_IMPLEMENTATION_ROADMAP.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/09_IMPLEMENTATION_ROADMAP.md) | Dependency-ordered 7-phase engineering roadmap |
| [10_TESTING_AND_VALIDATION.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/10_TESTING_AND_VALIDATION.md) | Mathematical, geometric, clinical-gold-standard, and system testing protocols |
| [11_RISK_AND_UNCERTAINTY_REGISTER.md](file:///C:/Users/Admin/.gemini/antigravity/scratch/REV-PROJ/docs/research/11_RISK_AND_UNCERTAINTY_REGISTER.md) | Evidence confidence, legal/medical risks, economic viability gaps, and open uncertainties |
