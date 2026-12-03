# Cost Calibrated Fraud Decision Engine & Asynchronous Agentic Triage

A payment risk decision system combining low-latency tabular scoring (XGBoost + post-hoc calibration) and unit-economic routing with a gated, asynchronous investigation layer.

Cost-calibrated payment fraud decision engine (XGBoost + 3-tier unit-economic routing) with gated asynchronous CrewAI + Gemini investigator triage.

# Business Context & Decision Economics
Payment fraud systems operate under a direct revenue vs risk trade-off:

  Missed Fraud (False Negatives): Absorbs direct chargeback principal, network dispute fees, and operational recovery overhead (cost_fn = $180).

  False Declines (False Positives): Blocks legitimate buyers at checkout, sacrificing immediate margin, customer trust, and future lifetime value (cost_fp = $25).

Friction-Adjusted Routing: A binary approve / block policy forces borderline transactions into costly hard declines. Introducing a middle step_up_mfa tier isolates ambiguous risk for lightweight verification while keeping clean traffic frictionless.

Latency & Cost Discipline: Real-time checkout authorization requires sub-100ms deterministic decisions and cannot absorb per-transaction LLM latency or API spend. Agentic workflows belong asynchronously downstream, where investigators manually synthesize flagged cases.

Core Architecture
Risk Scoring (XGBoost): Scores tabular transaction, velocity (C1–C14), time-delta (D1–D15), and device telemetry.

Probability Calibration (CalibratedClassifierCV + FrozenEstimator): Aligns raw tree scores with empirical fraud rates on a held-out calibration slice (X_cal) so thresholds reflect true risk rather than uncalibrated rank order.

Cost-Based Routing (approve / step_up_mfa / hard_decline): Optimizes action cutoffs directly against expected dollar loss (cost_fp = $25, cost_fn = $180) instead of a default 0.50 classification threshold.

Gated Async Triage (CrewAI + Gemini): Triggers exclusively on non-approved transactions (step_up_mfa and hard_decline, ~4.5% of evaluation traffic) to generate Pydantic-validated FraudTriageBrief summaries, degrading deterministically if API credentials or calls are unavailable.

Key Empirical Findings
Calibration vs. Ranking: Monotonic sigmoid calibration preserved PR-AUC (0.3472 on the 400-row full test slice) while improving Brier score (0.02631 → 0.02558), anchoring probability scale to dollar-cost optimization.

Small-Sample Failure Modes: Splitting a 400-row test window into 200-row calibration (5–8 fraud rows) and evaluation slices caused non-parametric isotonic calibration to produce flat probability ties (0.1429 across 7 flagged rows) and made cutoffs sensitive to individual transactions.

Threshold Sensitivity: Lowering t_block from 0.18 to 0.075 caught 0 additional fraud cases while blocking 4 extra legitimate buyers—increasing total cost by +$100 ($1,515 → $1,615) and doubling Type I FPR (0.78% → 1.81%).

Typology Segmentation: Clustering known fraud into operational profiles (Probable ATO, Carding / Velocity, Cross-Border, Standard Anomaly) confirmed distinct ticket-size and device/merchant signatures to guide step-up verification vs. hard blocks.

Production & Validation Roadmap
Chronological Scaling: Expand from the 2,000-row prototyping sample to the full 590,540-row IEEE-CIS dataset using strict TransactionDT time splits so calibration and threshold sweeps run on larger positive counts.

Policy Experimentation: Measure incremental net fraud savings and checkout conversion impact via randomized or geo/time holdouts rather than offline backtests alone.

Production Monitoring: Track score/feature drift (PSI), step-up MFA pass rates, and async triage fallback/latency metrics.

* **Feature Engineering (Shelved on Prototype Slice):** To test payment-risk signals beyond raw imputation, I added 9 features on top of the 19-column baseline—card-to-billing-region mismatch (`card1_addr1_mismatch`), whole-dollar and `$50`-multiple flags (`is_exact_dollar`, `is_round_50_multiple`), short-window vs. historical time-delta ratios (`d1_to_all_d_mean_ratio`, `d2_minus_d1_gap`), rare email domain crossed with missing identity/device footprint (`is_rare_email_domain`, `rare_email_x_missing_id_dev`, `email_x_product_code`), and max counter concentration (`max_c_concentration_share`), with lookup stats fit strictly on `train` to avoid leakage. On the 2,000-row sample (`~13–15` fraud cases in test), `ROC-AUC` moved (`0.6798 → 0.7170`) while `PR-AUC` dipped slightly (`0.1442 → 0.1385`)—not a clear, statistically reliable gain at this sample size, so I shelved further feature work until scaling to a larger, time-ordered (`TransactionDT`) slice.
