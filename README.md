# LAB 30 — مختبر الهندسة البحرية ومعمارية السفن | Marine Engineering & Naval Architecture Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · المطور مرتضى / Developer Mortada · Developer: MURTAZA

- المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-marine-naval/
- المستودع | Repository: https://github.com/Murtaza-omr/lab-marine-naval
- المنصة الموحدة | Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## الوصف | Description

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR، `?lang=ar|en`) بحسابات حقيقية لحظية ولوحة تحكم بـ14 مؤشراً حياً وسجل أحداث، ومساعدة صابونة AI داخل الصفحة تجيب محلياً عن بياناتك الحية والأسئلة العامة عبر خدمة صابونة. كل نموذج مبسط/تجريبي موسوم صراحة وحدوده موثقة داخل الصفحة وفي `docs/REFERENCES.md` و`docs/MODEL_LIMITS.md` — العيّنة الاصطناعية موسومة. **تعليمي فقط: ليس تصميم سفن ولا تصنيفاً (class) ولا شهادة سلامة، ولا بديلاً عن حسابات بدن حقيقي وبيانات أحواض ومعايير معتمدة. لا ادعاء CFD ولا قياسات حقيقية.**

An interactive bilingual (Arabic RTL / English LTR, `?lang=ar|en`) university lab with real live calculations, a 14-indicator live dashboard with event log, and an in-page Sabouna AI assistant that answers locally from your live data and sends general questions to the Sabouna service. Every simplified/empirical model is explicitly labelled with documented limits in the page and in `docs/REFERENCES.md` and `docs/MODEL_LIMITS.md` — the synthetic sample is labelled. **Educational only: not ship design, classification or safety certification, and no substitute for real hull calculations, tank data and approved standards. No CFD or real-measurement claims.**

## الوحدات | Modules

1. **الهيدروستاتيكا والاستقرار الابتدائي | Hydrostatics & initial stability** — ∇=L·B·T·Cb، إزاحة Δ[t]=ρ∇/1000، Awp=L·B·Cwp، TPC[t/cm]=ρ·Awp/100000 (ρ بـ kg/m³)، FWA=Δ/(4·TPC) mm، I_T≈k·L·B³/12 تقريب موسوم بمعامل k تدخله (0–1)، BM=I_T/∇، GM=KB+BM−KG مع حكم GM>0، GZ≈GM·sinθ تقريب زاوية صغيرة موسوم (تحذير فوق ~10°)، عزم استقامة Δ·g·GZ، رسم ميل مقصوص ±15° مع تظليل صلاحية ±10°. Displaced volume, displacement, waterplane area, TPC, fresh-water allowance, labelled k-factor waterplane inertia, BM, GM with stability verdict, labelled small-angle GZ, righting moment, heel chart.
2. **المقاومة والقدرة | Resistance & powering** — V بالعقدة→m/s، Re=V·Lwl/ν، Cf=0.075/(log₁₀Re−2)² خط ITTC-57 (يُرفض log₁₀Re≤2، وتحت Re<10⁶ تُعلَّم النتائج غير صالحة لنظام الاضطراب)، Rf=½ρSV²Cf، Rt=[(1+k)Rf+½ρSV²Cr]×(1+إضافة هواء/ملحقات %)، PE=Rt·V، قدرة عمود PE/ηD، Fn=V/√(g·Lwl)، سرعة بدن تجريبية موسومة 1.34√Lwl(ft) kn، رسم سرعة–قدرة. ITTC-57 friction, form factor, user Cr residuary, air/appendage allowance, effective/shaft power, Froude number, labelled empirical hull speed, speed–power chart.
3. **الرفّاص | Propeller** — Va=V(1−w)، J=Va/(nD)، P/D، انزلاق ظاهري/حقيقي، T=KT·ρn²D⁴، Q=KQ·ρn²D⁵، PD=2πnQ، η₀=J·KT/(2πKQ) (تحذير η₀>1 = معاملات غير متسقة)، عدد تكهف σ_Va=(patm+ρgh−pv)/(½ρVa²) فحص أولي موسوم فقط أعمى عن تحميل الشفرات وسرعة الطرف؛ منحنى η₀ مقصوص عند ١. Advance ratio, slip, thrust/torque/power from user KT/KQ, open-water efficiency with inconsistency warning, labelled cavitation screening.
4. **الأمواج والحركة | Waves & seakeeping** — مياه عميقة λ=gT²/2π، c=λ/T، cg=c/2، k، ω، حدة H/λ مقابل انكسار تقريبي ~1/7 موسوم، تردد لقاء ωe=ω+kV مقابلة / ω−kV لاحقة / ω جانبية مع Te=2π/|ωe| وr=|ωe|/ωn (عند V=c: ‏ωe=0 وTe→∞)، دورة ارتفاع طبيعية 2π√((m+a33)/(ρgAwp)) بكسر كتلة مضافة مدخل، تكبير M_SDOF ‏1/√((1−r²)²+(2ζr)²) مبسط موسوم (ليس RAO؛ رنين ζ=0 الدقيق يخفي التكبير فقط)، رسم مقابل دورة الموجة. Deep-water dispersion, steepness vs labelled ~1/7 breaking, encounter frequency by heading, heave natural period, labelled simplified SDOF magnification, response chart.
5. **المناورة والرسو | Maneuvering & berthing** — قوة دفة ½ρ·AR·V²·CL وعزم انحراف بذراع، طاقة رسو E=½·m·Vn²·Ce·Cc·Cs بعوامل مدخلة موسومة مع حذف Cm (الصيغة الكاملة بأسلوب PIANC: ‏E=½·Cm·m·Vn²·Ce·Cc·Cs) وتحذيرات معقولية CL>1.5 وعوامل>1 وVn>1 m/s، رد فعل مصد ≈2E/δ تقريب نابض خطي موسوم. Rudder force/yaw moment, berthing energy with labelled user factors, labelled linear fender reaction.
6. **تجارب بحرية CSV | Sea-trial CSV** — `speed_kn,power_kw` بتحقق صارم (ترويسة غير حساسة لحالة الأحرف، حقول مقتبسة مدعومة، رفض غير الرقمي ودون 10⁻⁶ وخارج النطاق وحقل>1000 حرف مع عدّ المرفوض، ٣ صفوف مقبولة على الأقل حتى 20000 صف بيانات، 5 MB بالبايت): انحدار لوغاريتمي P=a·Vᵇ، R² (فضاء لوغاريتمي)، RMSE (kW)، تنبؤ عند سرعة مدخلة مع تحذير استقراء، رسم نقاط+ملاءمة، عيّنة اصطناعية موسومة (P=2.2·V³ بالضبط) ومسح. بيانات CSV الخام تبقى على جهازك. Strict parsing with rejected-row counting, log-log power-law regression, R²/RMSE, prediction with extrapolation warning, points+fit chart, labelled synthetic sample. Raw CSV stays on your device.

## طريقة الاستخدام | How to use

1. افتح المعاينة وابدأ بلوحة التحكم: 14 مؤشراً حياً. Open the preview and start at the dashboard: 14 live indicators.
2. غيّر أي مدخل فتتحدث النتائج والرسوم والتحذيرات فوراً؛ المدخلات غير الصالحة تخفي نتائجها بدل قيم قديمة. Change any input; results, plots and warnings update instantly; invalid inputs hide their results instead of showing stale values.
3. جرّب رفع KG فوق KB+BM لرؤية GM سالباً، وسرعة فوق سرعة البدن التجريبية، وKT/KQ يجعلان η₀>1، وموجة حادة فوق 1/7. Try raising KG past KB+BM for negative GM, speed above empirical hull speed, KT/KQ making η₀>1, and steepness above 1/7.
4. في CSV الصق عمودي `speed_kn,power_kw` ثم اضغط «حلّل التجارب البحرية»، أو ارفع ملفاً فيُحلَّل تلقائياً (حد 5 MB)، أو جرّب العيّنة الاصطناعية الموسومة. Paste `speed_kn,power_kw` then press Analyse, upload a file for automatic analysis (5 MB limit), or try the labelled synthetic sample.
5. صدّر CSV/JSON (منظّف من حقن الصيغ وNaN/Infinity، بعلم `valid` موثق)، واسأل صابونة AI من الزر الأحمر. Export CSV/JSON (formula-injection and NaN/Infinity sanitised, documented `valid` flag), and ask Sabouna AI from the red button.
6. بدّل اللغة عربي/English أو استخدم `?lang=en`. Switch Arabic/English or use `?lang=en`.

## حدود المدخلات | Input caps (summary)

- هيدروستاتيكا: L [0.1,1000] m، B [0.1,200] m، T [0.01,60] m، Cb/Cwp (0,1]، ρ [500,2000] kg/m³، KB/KG [0,100] m، k [0,1]، ميل ±60°. Hydrostatics: L [0.1,1000] m, B [0.1,200], T [0.01,60], Cb/Cwp (0,1], ρ [500,2000], KB/KG [0,100], k [0,1], heel ±60°.
- مقاومة: V (0,60] kn، Lwl [1,1000] m، S [1,10⁶] m²، ν [10⁻⁸,10⁻³] m²/s، (1+k) [1,3]، Cr [0,0.1]، إضافة [0,200] %، ηD [0.01,1]، ρ [500,2000] kg/m³. Resistance: V (0,60] kn, Lwl [1,1000], S [1,1e6], ν [1e-8,1e-3], form [1,3], Cr [0,0.1], allowance [0,200]%, ηD [0.01,1], ρ [500,2000] kg/m³.
- رفّاص: V (0,60] kn، D [0.05,30] m، P [0.01,30] m، n (0,1000] rpm، w [0,1)، KT [0,2]، KQ [0,1]، h [0,60] m، patm [1000,200000] Pa، pv [0,50000] Pa، ρ [500,2000] kg/m³. Propeller: V (0,60], D [0.05,30], P [0.01,30], n (0,1000] rpm, w [0,1), KT [0,2], KQ [0,1], h [0,60], patm/pv as above, ρ [500,2000] kg/m³.
- أمواج: T [0.1,60] s، H [0,50] m، V [0,60] kn، m [1,10⁹] kg، a33/m [0,5]، Awp [1,10⁶] m²، ρ [500,2000] kg/m³، ζ [0,2]. Waves: T [0.1,60] s, H [0,50], V [0,60] kn, mass [1,1e9], added fraction [0,5], Awp [1,1e6], ρ [500,2000] kg/m³, ζ [0,2].
- مناورة: AR [0.01,500] m²، CL ±3، V [0,60] kn، ذراع [0,500] m، ρ [500,2000] kg/m³، m [1,10⁹] kg، Vn [0,5] m/s، Ce/Cc/Cs [0,3]، δ [0.001,10] m. Maneuvering: AR [0.01,500], CL ±3, V [0,60] kn, lever [0,500], ρ [500,2000] kg/m³, mass [1,1e9], Vn [0,5], factors [0,3], δ [0.001,10].
- CSV: سرعة [10⁻⁶,60] kn، قدرة [10⁻⁶,10⁶] kW، ٣ صفوف مقبولة على الأقل حتى 20000 صف بيانات، ≤5 MB بالبايت، سرعتان مختلفتان على الأقل، ترويسة `speed_kn,power_kw` غير حساسة لحالة الأحرف، سرعة تنبؤ (0,60] kn تُتحقق دائماً. CSV: speed [1e-6,60] kn, power [1e-6,1e6] kW, at least 3 accepted rows up to 20000 data rows, ≤5 MB in bytes, at least two distinct speeds, case-insensitive `speed_kn,power_kw` header, prediction speed (0,60] kn always validated.

## تعريف `valid` | Export `valid` definition

`valid=true` فقط عندما تكون كل المدخلات الأساسية في الأقسام 1–5 صالحة، والمقاومة ليست منخفضة رينولدز (Re≥10⁶)، وبيانات CSV إن حُلّلت صالحة (رفض CSV يجعلها false)، وسرعة التنبؤ صالحة بتنبؤ منتهٍ ما دام CSV محمّلاً. مفاتيح مدخلات التصدير تحمل الوحدات (مثل `heel_deg`، `mass_kg`، `rho_kgPerM3`). العيّنة الاصطناعية والنماذج المبسطة/التجريبية الموسومة تُعلَّم منفصلاً (`syntheticSample`, `labelledSimplifiedModels`) ولا تبطل وحدها. تحذيرات فيزيائية (GM≤0، η₀>1، حدة فوق 1/7، استقراء CSV) تُعرض في الصفحة ولا تُخفي النتائج الصالحة حسابياً.

`valid=true` only when all core inputs in sections 1–5 are valid, resistance is not low-Reynolds (Re≥1e6), analysed CSV data (if any) is valid (a rejected CSV makes it false), and the prediction speed is valid with a finite prediction while a CSV is loaded. Export input keys carry units (e.g. `heel_deg`, `mass_kg`, `rho_kgPerM3`). The synthetic sample and labelled simplified/empirical models are flagged separately (`syntheticSample`, `labelledSimplifiedModels`) and do not by themselves invalidate. Physical warnings (GM≤0, η₀>1, steepness above 1/7, CSV extrapolation) are shown in-page and do not hide mathematically valid results.

## الاعتماد والتواصل | Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## الترخيص | License

MIT — see `LICENSE`. المراجع وحدود النموذج | References & model limits: `docs/REFERENCES.md`, `docs/MODEL_LIMITS.md`.
