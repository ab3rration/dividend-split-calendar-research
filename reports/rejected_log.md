# Rejected Hypotheses Log

Do NOT re-test any hypothesis listed here.

| Date | Hypothesis ID | Summary | Reason Rejected | Key Metrics |
|---|---|---|---|---|
| 2027-01-01 | `FORM_NT_LARGE_CAP_RECOVERY_01` | Large-Cap Form NT Filing-Delay Short-Horizon Overreaction Recovery | The backtest fails multiple hard kill gates: Out-of-Sample (2025–2026) has only 6 independent events (well below the minimum requirement of 60), an OOS Net Profit Factor of 0.18 (below 1.25), an OOS Net Expectancy of -8.15% with a t-stat of -1.38 (violating expectancy > 0 and t-stat >= 2.0), and fails to beat the matched control group (+1.135% control return vs -8.15% net return). | OOS N=6, PF=0.18, Exp=-8.15%, t=-1.38, CtrlDiff=-9.28% |
| 2027-01-01 | `SPECIAL_DIVIDEND_HIKE_DRIFT_01` | Large-Cap Special Cash Dividend & Dividend Hike Announcement Drift | The out-of-sample (2025-2026) period yields only 20 events (failing the >= 60 independent events gate), a Net Profit Factor of 0.89 (failing the >= 1.25 gate), and a Net Expectancy of -0.24% with a t-stat of -0.22 (failing the expectancy > 0 and t-stat >= 2.0 gates). Therefore, the hypothesis fails multiple hard kill gates and is rejected. | OOS N=20, PF=0.89, Exp=-0.24%, t=-0.22, CtrlDiff=-0.70% |
