# 08 — Optical and Geometric Specifications

All equations, tolerances, and constants in this specification are grounded in verified standards (**ISO 21987:2017**, **ISO 8980-1:2017**, **ISO 8624:2020**, **ISO 8429**, **ANSI Z80.1-2025**, and **VCA DCS v3.14**).

---

## 1. Prescription Normalization & Power Vectors

### 1.1 Cylinder Transposition & Axis Convention
Per **ISO 8429**, cylinder axis $A \in (0^\circ, 180^\circ]$ (with $0^\circ \equiv 180^\circ$). All prescriptions and focimeter readings are normalized internally to **minus-cylinder form** ($C \le 0$):
- If $C_{\text{in}} > 0$:
  $$S = S_{\text{in}} + C_{\text{in}}, \qquad C = -C_{\text{in}}, \qquad A = \begin{cases} (A_{\text{in}} + 90^\circ) \bmod 180^\circ & \text{if } \neq 0 \\ 180^\circ & \text{if } 0 \end{cases}$$
- Principal meridian powers:
  $$F_1 = S \quad (\text{along } A), \qquad F_2 = S + C \quad (\text{along } A + 90^\circ)$$
  Let $F_{\max} = \max(|F_1|, |F_2|)$ denote the principal meridian with higher absolute power.

### 1.2 Thibos Power Vectors & Matrix Formalism
For indexing and exact oblique-cylinder error computation:
$$M = S + \frac{C}{2}, \qquad J_0 = -\frac{C}{2} \cos(2A), \qquad J_{45} = -\frac{C}{2} \sin(2A)$$
The $2 \times 2$ dioptric power matrix (Long / Keating formalism) is:
$$\mathbf{F} = \begin{pmatrix} F_{xx} & F_{xy} \\ F_{xy} & F_{yy} \end{pmatrix} = \begin{pmatrix} S + C \sin^2 A & -C \sin A \cos A \\ -C \sin A \cos A & S + C \cos^2 A \end{pmatrix}$$
Note that $\mathbf{F}$ is $180^\circ$-periodic in $A$ (rotating a lens by $\theta$ transforms $A \mapsto (A + \theta) \bmod 180^\circ$).

---

## 2. Optical Compatibility Tolerances

### 2.1 Reference Standards Comparison (Single-Vision Lenses)

#### A. Back Vertex Power & Cylinder Power

| Meridian / Sphere Range | ANSI Z80.1-2025 Sphere / Meridian Tol. | ANSI Z80.1-2025 Cylinder Tol. | ISO 21987:2017 Meridian Tol. ($F_{\max}$) | ISO 21987:2017 Cylinder Tol. |
| :--- | :--- | :--- | :--- | :--- |
| $\le 3.00\text{ D}$ | $\pm 0.13\text{ D}$ | $\le 2.00\text{ D}: \pm 0.13\text{ D}$ | $\pm 0.12\text{ D}$ | $\le 0.75: \pm 0.09\text{ D}$; $>0.75\text{–}4.00: \pm 0.12\text{ D}$; $>4.00\text{–}6.00: \pm 0.18\text{ D}$ |
| $> 3.00 \text{ to } \le 6.00\text{ D}$ | $\pm 0.13\text{ D}$ | $>2.00\text{–}4.50\text{ D}: \pm 0.15\text{ D}$ | $\pm 0.12\text{ D}$ | $\le 4.00: \pm 0.12\text{ D}$; $>4.00\text{–}6.00: \pm 0.18\text{ D}$; $>6.00: \pm 0.25\text{ D}$ |
| $> 6.00 \text{ to } \le 6.50\text{ D}$ | $\pm 0.13\text{ D}$ | $>4.50\text{ D}: \pm 4\%$ | $\pm 0.12\text{ D}$ | $\le 0.75: \pm 0.12\text{ D}$; $>0.75\text{–}6.00: \pm 0.18\text{ D}$; $>6.00: \pm 0.25\text{ D}$ |
| $> 6.50 \text{ to } \le 9.00\text{ D}$ | $\pm 2\%$ | $>4.50\text{ D}: \pm 4\%$ | $\pm 0.12\text{ D}$ | $\le 0.75: \pm 0.12\text{ D}$; $>0.75\text{–}6.00: \pm 0.18\text{ D}$; $>6.00: \pm 0.25\text{ D}$ |
| $> 9.00 \text{ to } \le 12.00\text{ D}$ | $\pm 2\%$ | $\pm 4\%$ | $\pm 0.18\text{ D}$ | $\le 0.75: \pm 0.12\text{ D}$; $>0.75\text{–}4.00: \pm 0.18\text{ D}$; $>4.00: \pm 0.25\text{ D}$ |
| $> 12.00 \text{ to } \le 20.00\text{ D}$ | $\pm 2\%$ | $\pm 4\%$ | $\pm 0.25\text{ D}$ | $\le 0.75: \pm 0.18\text{ D}$; $>0.75: \pm 0.25\text{ D}$ |

*(Source: [ISO 21987:2017 Table 1](https://preview.sist.si/sist-preview/65161/eb339d4bf0374be8b87f375056f646f5/ISO-21987-2017.pdf); [ANSI Z80.1-2015/2025 Vision Council Summary](https://thevisioncouncil.org/sites/default/files/ANSI%20Z80%201-2015_Quick%20Reference%20v2.pdf) & [OpenExamPrep 2026](https://open-exam-prep.com/study-guides/abo-advanced/dispensary-laws-standards/ansi-fda-ftc-standards)).*

#### B. Cylinder Axis Direction Tolerance ($\Delta \theta_{\max}$)
Let $\Delta\theta = \min\big(|A_{\text{lens,rot}} - A_{\text{buyer}}|, \; 180^\circ - |A_{\text{lens,rot}} - A_{\text{buyer}}|\big)$.

| Absolute Cylinder Power $|C|$ (D) | ANSI Z80.1-2025 | ISO 21987:2017 (Table 3) | Induced Cross-Cyl Blur Check ($2|C|\sin\Delta\theta$) |
| :--- | :--- | :--- | :--- |
| $< 0.12$ | Not defined | No requirement | $< 0.12\text{ D}$ |
| $\ge 0.12 \text{ to } \le 0.25$ | $\pm 14^\circ$ | $\pm 16^\circ$ | At $14^\circ$: $0.121\text{ D}$ |
| $> 0.25 \text{ to } \le 0.50$ | $\pm 7^\circ$ | $\pm 9^\circ$ | At $7^\circ$: $0.122\text{ D}$ |
| $> 0.50 \text{ to } \le 0.75$ | $\pm 5^\circ$ | $\pm 6^\circ$ | At $5^\circ$: $0.131\text{ D}$ |
| $> 0.75 \text{ to } \le 1.50$ | $\pm 3^\circ$ | $\pm 4^\circ$ | At $3^\circ, 1.50\text{ D}$: $0.157\text{ D}$ |
| $> 1.50 \text{ to } \le 2.50$ | $\pm 2^\circ$ | $\pm 3^\circ$ | At $2^\circ, 2.50\text{ D}$: $0.174\text{ D}$ |
| $> 2.50$ | $\pm 2^\circ$ | $\pm 2^\circ$ | — |

### 2.2 Guard-Banded Matching Budget (`PROPOSED`)
To prevent tolerance stacking from causing post-edging QC failure:
- **Direct-Fit Guard Band:** Subtract focimeter repeatability reserve $\epsilon_{\text{foc}} = 0.03\text{ D}$, $\epsilon_{\text{axis}} = 0.5^\circ$.
- **Re-Edge Guard Band:** Subtract focimeter + blocking/edging reserve $\epsilon_{\text{foc+edge}} = 0.03\text{ D}$ power, $\epsilon_{\text{axis,edge}} = 1.5^\circ$ (clamped so total allowable matching window never drops below $\pm 0.5^\circ$ for $|C| > 2.50\text{ D}$).

### 2.3 Binocular Prism Imbalance (Prentice's Rule via Power Matrix)
If the mounted optical centers have residual displacement $\mathbf{d}_R = (\Delta x_R, \Delta y_R)^T$ and $\mathbf{d}_L = (\Delta x_L, \Delta y_L)^T$ (in mm) relative to the buyer's centration points $(\text{PD}_{\text{mono}}, \text{OCHT})$:
$$\mathbf{P}_R = \frac{1}{10} \mathbf{F}_R \mathbf{d}_R, \qquad \mathbf{P}_L = \frac{1}{10} \mathbf{F}_L \mathbf{d}_L$$
(using standard ophthalmic base-in/base-out/base-up/base-down sign convention so horizontal imbalance sums/subtracts nasal/temporal directions properly: $x_{\text{nasal}}$ adds prism of opposite base direction across OD and OS, i.e., if $+x$ is frame-right for both eyes when viewed from front, $\Delta P_x = P_{x,R} - P_{x,L}$ and $\Delta P_y = P_{y,R} - P_{y,L}$ in the same frame coordinate system!).
- **ANSI Z80.1-2025 Limits (Single Vision, No Prescribed Prism):**
  - Vertical imbalance $|\Delta P_y| \le 0.33\ \Delta$ (for $|F_{\max}| \le 3.375\text{ D}$), or $|\Delta y_R - \Delta y_L| \le 1.0\text{ mm}$ ($> 3.375\text{ D}$).
  - Horizontal imbalance $|\Delta P_x| \le 0.67\ \Delta$ (for $|F_{\max}| \le 2.75\text{ D}$), or $|\Delta x_R - \Delta x_L| \le 2.5\text{ mm}$ ($> 2.75\text{ D}$).
- **ISO 21987:2017 Limits (Table 5, 0–2 Δ ordered prism):**
  - Horizontal: $\pm 0.67\ \Delta$ ($|S| \le 3.37\text{ D}$), or $\pm (0.2 \times |S|)$ ($> 3.37\text{ D}$).
  - Vertical: $\pm 0.50\ \Delta$ ($|S| \le 5.00\text{ D}$), or $\pm (0.1 \times |S|)$ ($> 5.00\text{ D}$).

---

## 3. Geometric Compatibility & Frame Matching Math

### 3.1 Frame Boxing & Required Centration Point (ISO 8624:2020)
Let target frame have boxed width $A$, boxed height $B$, bridge $\text{DBL}$, effective diameter $\text{ED}$, and buyer monocular PDs $\text{PD}_R, \text{PD}_L$:
$$\text{Frame PD} = A + \text{DBL}$$
Horizontal decentration relative to frame boxed center $(0, 0)$ (positive = inward/nasal):
$$\text{dec}_{x,R} = \frac{A + \text{DBL}}{2} - \text{PD}_R, \qquad \text{dec}_{x,L} = \frac{A + \text{DBL}}{2} - \text{PD}_L$$
Vertical decentration (if fitting height $\text{OCHT}$ specified, else $0$):
$$\text{dec}_y = \text{OCHT} - \frac{B}{2}$$
In a unified eye-local frame coordinate system where $+x$ is **nasal** and $+y$ is **up**, the required optical center inside the target frame contour $\Omega_{\text{frame}}$ is $\mathbf{c}_{\text{req}} = (\text{dec}_x, \text{dec}_y)$.

### 3.2 VCA / OMA Trace Decoding (DCS v3.14)
Given `TRCFMT=1;N;E;side;F` and radii $r_k$ in $0.01\text{ mm}$ ($k = 0 \dots N-1$):
$$\phi_k = \frac{2\pi k}{N}, \qquad x_k = \frac{r_k}{100} \cos\phi_k, \qquad y_k = \frac{r_k}{100} \sin\phi_k$$
Per `DCS v3.14` / `vca-guide`: points proceed counter-clockwise from $0^\circ$ (3 o'clock viewed from examiner facing wearer). Right eye (`R`) $0^\circ$ is nasal; Left eye (`L`) $0^\circ$ is temporal, so converting to nasal-positive coordinates mirrors $x_L \mapsto -x_L$ (or $\phi \mapsto 180^\circ - \phi$).

### 3.3 Used-Lens Polygon Nesting Problem (Re-Edging & Direct-Fit)
Let $\Omega_{\text{lens}} \subset \mathbb{R}^2$ be the measured loose lens contour with its spotted optical center at $\mathbf{o}_{\text{lens}} = (x_{\text{OC}}, y_{\text{OC}})$ and $180^\circ$ reference axis aligned to $+x$.
Let $\Omega_{\text{usable}} = \big(\Omega_{\text{lens}} \setminus \bigcup_i B(\mathbf{h}_i, r_{\text{hole}})\big) \ominus B(0, \delta)$ where:
- $B(\mathbf{h}_i, r_{\text{hole}})$ are exclusion circles ($r_{\text{hole}} = 3.0\text{ mm}$) around any existing rimless drill holes,
- $\delta$ is the total inward radial safety margin:
  - $\delta = 1.0\text{ mm}$ for `.oma` tracer contour (`0.5 mm` kerf/bevel removal + `0.5 mm` safety),
  - $\delta = 1.5\text{ mm}$ if changing bevel type (`V-bevel <-> semi-rimless groove`),
  - $\delta = 2.0\text{ mm}$ for ArUco photo-derived contour (`1.0 mm` CV uncertainty + `1.0 mm` edging allowance).

**Containment Test:**
Translate $\Omega_{\text{lens}}$ so $\mathbf{o}_{\text{lens}}$ maps to $\mathbf{c}_{\text{req}} + \mathbf{u}$ (where $\mathbf{u} = (\Delta x, \Delta y)$ is a small allowable prism offset within individual PRP tolerance, $|\mathbf{u}| \le 1.0\text{ mm}$ and satisfying binocular prism imbalance), and rotate by $\theta$:
$$\text{Candidate Angles } \Theta = \begin{cases} \{0^\circ, 5^\circ, \dots, 355^\circ\} & \text{if } |C| < 0.12\text{ D and standard spherical SV} \\ [\Delta\theta_0 - \Delta\theta_{\text{lim}}, \Delta\theta_0 + \Delta\theta_{\text{lim}}] \cup [\Delta\theta_0 + 180^\circ \pm \Delta\theta_{\text{lim}}] & \text{if } |C| \ge 0.12\text{ D and standard SV} \\ [-\Delta\theta_{\text{lim}}, +\Delta\theta_{\text{lim}}] & \text{if } \text{FREEFORM\_SV} \text{ (no } 180^\circ \text{ flip)} \end{cases}$$
where $\Delta\theta_0 = A_{\text{buyer}} - A_{\text{lens}}$.
A valid **Re-Edge Match** exists iff $\exists (\theta \in \Theta, \mathbf{u})$ such that:
$$\Omega_{\text{frame}} \subseteq T_{\mathbf{c}_{\text{req}} + \mathbf{u}} \circ R_\theta (\Omega_{\text{usable}})$$
Computed via `Shapely`: `usable_transformed.covers(frame_poly)`, maximizing minimum boundary clearance `frame_poly.exterior.distance(usable_transformed.exterior)`!

**Direct-Fit Match:** Exists iff $\theta \in [-\Delta\theta_{\text{lim}}, +\Delta\theta_{\text{lim}}]$ (or $\pm 1^\circ$ symmetric round frame exception), edge bevel types match exactly (`V_BEVEL == V_BEVEL`), base curve $|\text{BC}_{\text{lens}} - \text{FCRV}_{\text{frame}}| \le 1.0\text{ D}$, and Hausdorff distance $d_H(\Omega_{\text{frame}}, R_\theta(\Omega_{\text{lens}})) \le 0.25\text{ mm}$ with area overlap $\ge 98.5\%$.

---

## 4. Worked Numerical Example

**Scenario:**
- **Buyer OD Rx:** `-3.00 DS / -1.00 DC x 090`, $\text{PD}_R = 31.0\text{ mm}$, $\text{OCHT}_R = 19.0\text{ mm}$.
- **Available Loose Lens #L-402 (Hi-Index 1.67, AR intact, V-bevel, BC 2.0 D):**
  - Focimeter verified: `-3.00 DS / -1.00 DC x 085` (notice $5^\circ$ axis difference!).
  - Contour: Aviator-like teardrop `56 × 48 mm` (`OMA` trace), `OC` located `4.0 mm` nasal and `2.0 mm` above geometric center.
- **Candidate Target Frame #F-108:** Rectangular full-rim acetate (`A = 50 mm`, `B = 34 mm`, `DBL = 18 mm`, `FCRV = 2.5 D`).

**Step 1 — Optical Check (`ANSI Z80.1-2025`):**
- Sphere difference: $0.00\text{ D}$ (Pass, limit $\pm 0.13\text{ D}$).
- Cylinder difference: $0.00\text{ D}$ (Pass, limit $\pm 0.13\text{ D}$).
- Axis difference *before rotation*: $|85^\circ - 90^\circ| = 5^\circ$ (Fails unrotated! Limit for `1.00 DC` is $\pm 3^\circ$).
- **With Re-Edge Rotation $\theta = +5.0^\circ$:** New effective axis $= 85^\circ + 5^\circ = 90.0^\circ$ ($\Delta\theta = 0.0^\circ$, **Pass** with full $\pm 3.0^\circ$ margin; guard-banded re-edge margin $\pm 1.5^\circ$ satisfied!).

**Step 2 — Decentration & Frame Geometry:**
- $\text{dec}_{x,R} = \frac{50 + 18}{2} - 31.0 = 34.0 - 31.0 = +3.0\text{ mm}$ (nasal).
- $\text{dec}_{y,R} = 19.0 - \frac{34}{2} = +2.0\text{ mm}$ (up).
- Required OC in frame: $\mathbf{c}_{\text{req}} = (+3.0, +2.0)\text{ mm}$.
- Aligning `#L-402`'s OC $(+4.0, +2.0)$ to $\mathbf{c}_{\text{req}} = (+3.0, +2.0)$ shifts the loose lens `1.0 mm` temporally relative to `#F-108` and rotates it $+5^\circ$.
- Checking `#F-108` (`50 × 34 mm`) inside `#L-402` (`56 × 48 mm` eroded by $\delta = 1.0\text{ mm}$): temporal extent of `#L-402` from OC is $28 + 4 = 32\text{ mm} > 25 + 1 = 26\text{ mm}$; nasal extent from OC is $28 - 4 = 24\text{ mm}$; frame needs $25 - 3 = 22\text{ mm}$ nasal! Minimum boundary clearance $= +2.0\text{ mm}$ (**Pass**!).
- Base curve check: $|2.0 - 2.5| = 0.5\text{ D} \le 1.0\text{ D}$ (**Pass**).
- Bevel check: `V-bevel` -> `full-rim acetate` with `≥ 2.0 mm` radial trim (**Pass**).

**Result:** **COMPATIBLE (RE-EDGE FIT)** — Clear explanation returned to buyer & lab: *"Exact Rx match after +5° rotational alignment; +2.0 mm minimum perimeter margin; High-Index 1.67 savings vs new custom lens."*
