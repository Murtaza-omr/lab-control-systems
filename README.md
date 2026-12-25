# LAB 16 — مختبر أنظمة التحكم والتغذية الراجعة | Control Systems & Feedback Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) في ملف واحد `index.html` بلا مكتبات خارجية: استجابة خطوة من الدرجة الثانية مع مقارنة CSV مقاسة، دالة تحويل وأقطاب وRouth–Hurwitz، مخططات Bode (مقدار وطور) وNyquist وهوامش استقرار، محلّ جذور، تحكم PID مع تأخير وتشبع وضبط FOPDT، وفضاء حالة مع قابلية تحكم وملاحظة ووضع أقطاب Ackermann — كلها محسوبة لحظياً من المدخلات مع حدود نموذج موثقة وبلا أي ادعاء قياسات حقيقية.

A bilingual (Arabic RTL / English LTR) interactive university lab in a single `index.html` with no external libraries: second-order step response with measured-CSV comparison, transfer functions with poles and Routh–Hurwitz, Bode (magnitude and phase) and Nyquist plots with stability margins, root locus, PID control with delay, saturation and FOPDT tuning, and state space with controllability, observability and Ackermann pole placement — all computed live from inputs, with documented model limits and no claim of real measurements.

## الروابط | Links

- المعاينة | Preview: https://murtaza-omr.github.io/lab-control-systems/
- المستودع | Repository: https://github.com/Murtaza-omr/lab-control-systems
- المنصة الموحدة للمختبرات | Unified Labs Platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## طريقة الاستخدام | How to use

### بالعربية

1. افتح `index.html` في المتصفح (أو رابط المعاينة). بدّل اللغة من زرّي العربية/English، أو استخدم `?lang=ar` و`?lang=en`.
2. لوحة التحكم في الصدارة تعرض 14 مؤشراً محسوباً حياً من مدخلات الوحدات الست، وفيها خطوات الاستخدام.
3. **استجابة الخطوة:** عدّل K وωn وζ والأفق، وراقب التجاوز وزمن الذروة/الصعود/الاستقرار. استورد قياسك CSV بأعمدة `t,y` (حد 5000 صف) لحساب RMSE/MAE، أو جرّب العيّنة الاصطناعية الموسومة.
4. **دالة التحويل:** أدخل معاملات البسط والمقام من أعلى درجة مفصولة بمسافات (درجة قصوى 8)، وراقب الأقطاب/الأصفار وجدول Routh ونوع النظام وess.
5. **Bode وNyquist:** لنفس دالة التحويل — مقدار وطور وهوامش GM/PM (الأسوأ عند تعدد العبورات) ومسافة Nyquist عن ‎−1.
6. **محلّ الجذور:** أدخل N وD وأقصى كسب، وراقب الجذور المغلقة والكسب الحرج المنقّح عددياً.
7. **PID:** عدّل النبتة والتأخير والمكاسب والمطلوب والاضطراب وحد المشغّل، وراقب التجاوز وIAE/ISE والتشبع. وقارن ضبط Ziegler–Nichols وCohen–Coon وIMC لنموذج FOPDT.
8. **فضاء الحالة:** أدخل A وB وC وD والأقطاب المطلوبة، وراقب قابلية التحكم/الملاحظة وكسب Ackermann والتحقق من A−BK.
9. صدّر النتائج CSV/JSON من أزرار اللوحة، واسأل صابونة AI (الكرة الحمراء) عن بيانات المختبر الحية، وراجع سجل الأحداث وقسم النظرية والحدود.

### In English

1. Open `index.html` in a browser (or the preview link). Switch language with the العربية/English buttons, or use `?lang=ar` / `?lang=en`.
2. The dashboard at the top shows 14 indicators computed live from the six module inputs, with usage steps.
3. **Step response:** edit K, ωn, ζ and horizon; watch overshoot and peak/rise/settling times. Import your `t,y` CSV measurement (5000-row cap) for RMSE/MAE, or try the labelled synthetic sample.
4. **Transfer function:** enter numerator/denominator coefficients highest-degree first, space-separated (max degree 8); watch poles/zeros, the Routh array, system type and ess.
5. **Bode & Nyquist:** for the same transfer function — magnitude, phase, GM/PM margins (worst case under multiple crossovers) and Nyquist distance to −1.
6. **Root locus:** enter N, D and maximum gain; watch closed-loop roots and the numerically refined critical gain.
7. **PID:** edit plant, delay, gains, setpoint, disturbance and actuator limit; watch overshoot, IAE/ISE and saturation. Compare Ziegler–Nichols, Cohen–Coon and IMC tuning for an FOPDT model.
8. **State space:** enter A, B, C, D and desired poles; watch controllability/observability, the Ackermann gain and A−BK verification.
9. Export results as CSV/JSON from the dashboard buttons, ask Sabouna AI (the red ball) about live lab data, and check the event log and theory/limits section.

## المعادلات باختصار | Equations in brief

```text
Step:     G(s)=K·ωn²/(s²+2ζωn·s+ωn²) · Mp=e^(−πζ/√(1−ζ²)) · tp=π/(ωn√(1−ζ²)) · ts,2%≈4/(ζωn) (0<ζ<1)
TF:       poles/zeros by Durand–Kerner · Routh first-column sign changes = RHP poles
          type = net integrators · ess from Kp/Kv/Ka (unity feedback, stable loop assumed)
Freq:     G(jω) log sweep 1e-3..1e3 rad/s · GM/PM worst crossover, PM normalised to (−180,180]
Locus:    1+K·N(s)/D(s)=0 at 140 gains · critical K refined by bisection on max Re
PID:      u=Kp·e+Ki·∫e+Kd·d(−y)/dt (filtered), saturation, conditional anti-windup, buffer delay
FOPDT:    ZN Kp=1.2τ/(Kθ) · Cohen–Coon · IMC/Rivera Kp=(τ+θ/2)/(K(λ+θ/2))
State:    ctrb=[B AB], obsv=[C;CA] · Ackermann K=[0 1]·ctrb⁻¹·φ(A) · u=−Kx+Nbar·r
```

## حدود النموذج | Model limits

كل النماذج خطية ثابتة الزمن (LTI) تعليمية؛ لا لاخطيات ولا ضوضاء ولا تكميم. مقاييس الخطوة التحليلية لـ0<ζ<1 فقط. الهوامش من مسح لوغاريتمي محدود واستيفاء. قواعد الضبط تجريبية تاريخية لا تضمن استقرار نبتة حقيقية. Ackermann لنظام 2×2 أحادي الدخل. لا نتيجة هنا قياس حقيقي — القياس الوحيد هو CSV الذي تستورده أنت، والعيّنة الاصطناعية موسومة في الواجهة والتصدير.

All models are linear time-invariant (LTI) teaching models; no nonlinearities, noise or quantisation. Analytic step metrics only for 0<ζ<1. Margins come from a bounded logarithmic sweep with interpolation. Tuning rules are historical heuristics and guarantee no real plant's stability. Ackermann is SISO 2×2. No result here is a real measurement — the only measurement is a CSV you import, and the synthetic sample is labelled in the UI and in exports.

## التواصل | Contact

المطور مرتضى / Developer Mortada · Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## الترخيص | License

MIT — see [LICENSE](LICENSE).
