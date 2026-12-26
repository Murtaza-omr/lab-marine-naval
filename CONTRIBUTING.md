# Contributing — LAB 30 Marine Engineering & Naval Architecture Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Keep every simplified/empirical model explicitly labelled with documented limits, in both Arabic and English (waterplane-inertia factor k, small-angle GZ, empirical hull speed, constant KT/KQ, cavitation screening σ, SDOF magnification, user berthing factors, linear fender reaction).
- No fake data presented as real; synthetic samples must be labelled; coefficients and defaults are educational examples, never a specific real ship.
- Constants and definitions (g = 9.81 m/s², 1 kn = 1852/3600 m/s, ITTC-57 line, TPC/FWA definitions) must stay stated in the page and docs; changing them requires updating both.
- Educational only: never present results as ship design, classification or safety certification.
- Test numeric changes against known values (e.g. λ for T = 8 s ≈ 99.92 m, Cf at Re = 10⁸, regression recovering b = 3 on exact cubic data) before submitting.
