# Scientific References & Model Notes | المراجع العلمية وملاحظات النموذج

LAB 16 — Control Systems & Feedback Lab · MURTAZA ENGINEERING & TECHNOLOGY LABS
Developer: MURTAZA · المطور مرتضى / Developer Mortada

## References | المراجع

1. Ogata, K. *Modern Control Engineering*. Pearson.
   — Second-order step metrics, Routh–Hurwitz, root locus, frequency response, state space and Ackermann's formula.
2. Nise, N. S. *Control Systems Engineering*. Wiley.
   — System type and steady-state error, gain/phase margins, Nyquist criterion.
3. Franklin, G. F., Powell, J. D. & Emami-Naeini, A. *Feedback Control of Dynamic Systems*. Pearson.
   — PID structure, anti-windup, derivative-on-measurement, controllability/observability.
4. Åström, K. J. & Hägglund, T. *PID Controllers: Theory, Design and Tuning*. ISA.
   — FOPDT models and tuning practice.
5. Ziegler, J. G. & Nichols, N. B. (1942). Optimum settings for automatic controllers. *Trans. ASME* 64.
6. Cohen, G. H. & Coon, G. A. (1953). Theoretical consideration of retarded control. *Trans. ASME* 75.
7. Rivera, D. E., Morari, M. & Skogestad, S. (1986). Internal model control. *Ind. Eng. Chem. Process Des. Dev.* 25.

## Model notes | ملاحظات النموذج

- All models are LTI teaching models. Analytic step metrics (Mp, tp, tr, ts)
  are shown only for 0<ζ<1; ts≈4/(ζωn) is an envelope approximation, labelled ≈.
- Polynomial roots use Durand–Kerner iteration; degree is capped at 8 so the
  140-gain root locus stays responsive. Routh array is normalised by the
  largest coefficient; ε and zero-row cases are flagged in the UI.
- Bode/Nyquist margins come from a 2400-point logarithmic sweep
  (1e-3..1e3 rad/s) with interpolation; with multiple crossovers the worst
  (lowest) GM/PM is shown and the crossover count is reported. PM is
  normalised to (−180, 180]. Nyquist distance is the minimum over sweep points.
- Root-locus critical gain is refined by bisection on max Re(closed roots)
  and labelled a numerical estimate; stabilising vs destabilising crossings
  are distinguished.
- PID simulation: fixed-step RK4 plant, transport delay as a time buffer,
  actuator saturation, conditional-integration anti-windup, filtered
  derivative-on-measurement (0.05 s filter). IAE/ISE include the
  post-disturbance interval and are labelled as such.
- FOPDT tuning rules (ZN / Cohen–Coon / IMC) are historical heuristics;
  they guarantee no real plant's stability.
- State space is 2×2 SISO with y=Cx+Du; Ackermann requires full
  controllability (scale-invariant determinant test); the reference
  prefilter Nbar sets closed-loop DC gain to 1 when possible.
- No result is a real measurement. The only measurement is a user-imported
  t,y CSV (5000-row cap, t≥0); the synthetic sample is labelled in the UI,
  the event log and exports (source: synthetic-sample).
