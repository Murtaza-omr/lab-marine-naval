# References — LAB 30 Marine Engineering & Naval Architecture Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

ملخص عربي: مراجع تعليمية — هيدروستاتيكا واستقرار ومقاومة ورفّاص من SNAME وMolland وآخرين، خط ITTC-57، أمواج وحركة من Faltinsen، ومفاهيم رسو PIANC تعليمياً فقط.

Educational lab. Simplified/empirical models are labelled in the page; see `MODEL_LIMITS.md`.

1. **Hydrostatics, stability, resistance, propulsion** — Lewis, E. V. (ed.), *Principles of Naval Architecture*, SNAME: displaced volume, waterplane properties, metacentric height, resistance components and propeller coefficients.
2. **Ship resistance and propulsion** — Molland, A. F., Turnock, S. R. & Hudson, D. A., *Ship Resistance and Propulsion: Practical Estimation of Ship Propulsive Power*, Cambridge University Press: form factor, residuary resistance, propulsive efficiency, open-water KT/KQ definitions.
3. **ITTC-57 friction line** — Cf = 0.075/(log₁₀Re−2)², the standard ITTC correlation line (ITTC Recommended Procedures, referenced educationally only; this lab does not apply ITTC extrapolation procedures).
4. **Waves and ship motions** — Faltinsen, O. M., *Sea Loads on Ships and Offshore Structures*, Cambridge University Press: deep-water dispersion, encounter frequency, heave added mass and natural period concepts. The M_SDOF magnification here is a labelled simplified teaching model, not an RAO from this reference.
5. **Berthing energy** — ½·m·Vn² with correction factors follows the form of PIANC fender-design guidance concepts, educationally only; factor values here are user inputs, not PIANC values, and fender reaction is a labelled linear-spring approximation.
6. **Empirical hull speed** — 1.34√Lwl(ft) kn is a traditional labelled empirical rule for displacement hulls, stated as such in the page; it is not a physical limit.

Constants: g = 9.81 m/s². Speed conversion exact: 1 kn = 1852/3600 m/s. With ρ in kg/m³: Δ[t] = ρ∇/1000 and TPC[t/cm] = ρ·Awp/100000. FWA[mm] = Δ[t]/(4·TPC).
