# Model limits — LAB 30 Marine Engineering & Naval Architecture Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

**ملخص عربي: تعليمي فقط، النماذج المبسطة/التجريبية موسومة داخل الصفحة، وليس تصميم سفن ولا تصنيفاً ولا شهادة سلامة. لا ادعاء CFD ولا قياسات حقيقية.

Educational only: not ship design, classification, or safety certification. No CFD or real-measurement claims. No substitute for real hull calculations, tank data and approved standards.**

## Section 1 — Hydrostatics & initial stability
- ∇ = L·B·T·Cb, Awp = L·B·Cwp, TPC and FWA = Δ/(4·TPC) are exact given the entered coefficients; Cb/Cwp/KB/KG are user inputs, not derived from a hull form or loading condition.
- Waterplane inertia I_T ≈ k·L·B³/12 is a **labelled approximation** with user shape factor k ∈ [0,1] (k=1 is the rectangle; real waterplanes need integration of the actual waterplane). BM and GM inherit this approximation.
- GM is **initial** stability near upright only. No full GZ curve, downflooding, free-surface correction, wind/weather criteria, or intact/damage stability assessment.
- GZ ≈ GM·sinθ is a **labelled small-angle approximation**; the page warns above about 10°, clips the chart to ±15° with the ±10° validity band shaded, and clamps an out-of-range heel marker to the edge with a note. It must not be used at large heel angles.
- With ρ in kg/m³: Δ[t] = ρ∇/1000 and TPC[t/cm] = ρ·Awp/100000.

## Section 2 — Resistance & powering
- Cf = 0.075/(log₁₀Re−2)² is the standard ITTC-57 friction correlation line; inputs with log₁₀Re ≤ 2 are rejected rather than extrapolated. Below Re < 1e6 (outside the assumed turbulent regime) results are shown but flagged invalid (`lowReynolds`, export `valid=false`). ηD is capped to [0.01,1].
- Form factor (1+k), residuary coefficient Cr, wetted surface S and air/appendage allowance are **user inputs**; constant Cr does not capture wave-making humps, trim/sinkage, roughness, fouling, shallow water or sea margin. No real-hull resistance prediction is claimed.
- Hull speed 1.34√Lwl(ft) kn is a **labelled empirical rule** for conventional displacement hulls, not a physical limit; invalid for planing/slender/multihull forms.

## Section 3 — Propeller
- KT/KQ are **constant user inputs**; real open-water curves vary with J, pitch ratio, blade-area ratio, skew, Reynolds number and cavitation. The rpm chart holds KT/KQ constant and is labelled as such.
- η₀ > 1 is flagged as physically inconsistent coefficients; the η₀ chart curve excludes/clips the impossible η₀>1 region with an η₀=1 reference line. KQ = 0 makes η₀ undefined (hidden, no ghost η₀ axis).
- Cavitation number σ_Va is **labelled Va-based screening only**, blind to blade loading, tip speed and wake distribution: σ_Va < 1 is flagged as possible risk, a non-positive numerator (pv ≥ patm+ρgh) invalidates the screening, and Va near zero makes σ_Va blow up meaninglessly. σ_Va alone neither proves nor excludes cavitation; blade loading, wake distribution and tunnel tests govern real assessment.

## Section 4 — Waves & seakeeping
- **Deep-water relations only** (depth ≳ λ/2), single regular wave: λ = gT²/2π, c = λ/T, cg = c/2. No finite-depth dispersion, wave spectra, directionality or nonlinear waves.
- Steepness breaking limit H/λ ≈ 1/7 is a **labelled approximate** regular-wave limit.
- Encounter frequency uses heading sign only (head ω+kV, following ω−kV, beam ω); no oblique-heading projection. In following seas with V>c the ship overtakes the wave phase (ωe<0) and Te=2π/|ωe|, r=|ωe|/ωn; at ωe=0 exactly (V=c) Te→∞ and the encounter period is hidden.
- Heave natural period uses user added-mass fraction a33/m and waterplane area; M_SDOF magnification 1/√((1−r²)²+(2ζr)²) is a **labelled simplified teaching model, not an RAO** and predicts no motion amplitude. At ζ=0 exact resonance (r=1) the magnification is unbounded and hidden while other results remain. The chart magnification axis is capped at 50 (labelled). Real seakeeping needs strip/panel theory with hull geometry.

## Section 5 — Maneuvering & berthing
- Rudder force ½ρ·AR·V²·CL with **constant user CL**; no stall, aspect-ratio, hull/propeller interaction or rudder-rate effects. Yaw moment is force × entered lever only.
- Berthing energy E = ½·m·Vn²·Ce·Cc·Cs with **labelled user factors** and **Cm omitted** — the full PIANC-style form is E = ½·Cm·m·Vn²·Ce·Cc·Cs (hydrodynamic mass factor Cm, plus a separate abnormal-berthing factor for design energy), so omitting Cm can underestimate energy. Not PIANC standard values and not berthing design. Plausibility warnings flag CL>1.5, any factor >1, and Vn>1 m/s. No tug assistance, current/wind, or fender-system selection.
- Fender reaction ≈ 2E/δ assumes a **labelled linear spring** absorbing all energy over deflection δ; real fenders are nonlinear and rated by manufacturer curves.

## Section 6 — Sea-trial CSV
- Strict parsing: `speed_kn,power_kw` header (case-insensitive), quoted fields supported, decimal/scientific numerals only, speed [1e-6,60] kn, power [1e-6,10⁶] kW, at least 3 accepted rows up to 20000 data rows, 5 MB measured in bytes, per-field 1000-char cap; rejected rows are counted and reported, valid rows analysed. A non-finite fit fails cleanly with no fake values. Prediction speed (0,60] kn is always validated; an invalid prediction while a CSV is loaded makes export `valid=false`.
- Log-log least-squares power law P = a·Vᵇ is **descriptive of the supplied data only**; R² is in log space, RMSE in kW. Extrapolation beyond the measured speed range is warned about. No sea-trial corrections (wind, waves, draft, trim, water temperature/density) and no acceptance criteria.
- The built-in sample is **synthetic and labelled** (exactly P = 2.2·V³); it is not a real ship measurement. Raw CSV stays on the user's device.
