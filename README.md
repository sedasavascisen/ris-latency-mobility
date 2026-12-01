# Latency-Aware Phase Optimization for RIS Serving Mobile Users — code and results

Code and stored measurement results for

> S. Savaşçı Şen, A. Çalhan, M. Cicioğlu, "Latency-Aware Phase Optimization for Reconfigurable
> Intelligent Surfaces Serving Mobile Users," submitted to *IEEE Transactions on Wireless
> Communications*, 2026.

Each RIS phase optimizer is evaluated on the channel that exists when its computation ends (the
*effective rate*), with measured latencies, in a 3GPP TR 38.901 indoor-office multi-user MISO downlink
with walking users.

## Layout

| Path | Contents |
|---|---|
| `ris_mu/` | Simulation package: channel model with mobility, system equations, baselines, learned update rule (`ris_mu/mumiso/`) |
| `scripts/` | One script per main experiment; each writes a JSON file to `results/` |
| `results/` | Stored measurement results behind every table and figure |
| `paper/make_paper_assets.py` | Builds the tables (`paper/tables/`) and figures (`paper/figures/`) from `results/` |
| `paper/make_tab_tracking_corrected.py` | Builds Table V from the corrected periodic-operation run |
| `paper/supplementary.tex` | Source of the supplementary material |
| `thesis_exp/` | Corrected periodic-operation results (Table V), the one-thread latency re-measurement and the calibrated step-count rule |

## Quick start

```bash
pip install -r requirements.txt
python3 paper/make_paper_assets.py          # tables and figures from results/
python3 paper/make_tab_tracking_corrected.py  # Table V
```

## Which script produces which result

| Paper item | Script | Stored result |
|---|---|---|
| Fig. 1 (scenario) | `scripts/mumiso_scenario_geometry.py` | `results/mumiso_scenario_geometry.json` |
| Table III, Fig. 2 (effective rates, aging curves) | `scripts/mumiso_aging.py --no-learned --tag aging_fixzf`, `scripts/mumiso_aging_stats.py` | `results/mumiso_aging_fixzf.json`, `results/mumiso_aging_stats.json` |
| Fig. 3 (step sweep), step-size and Armijo checks | `scripts/mumiso_aging_sweep.py`, `scripts/mumiso_aging_sensitivity.py`, `scripts/mumiso_step_scaling.py` | `results/mumiso_aging_sweep_repro.json`, `results/mumiso_aging_sensitivity.json`, `results/mumiso_aging_lr*.json`, `results/mumiso_step_scaling.json` |
| Fig. 4, Proposition 1 (scaling of the optimum, small-delay model, N = 64) | `scripts/mumiso_step_scaling.py`, `scripts/mumiso_optimum_model.py`, `scripts/mumiso_optimum_model_checks.py` | `results/mumiso_step_scaling.json`, `results/mumiso_optimum_model*.json` |
| Calibrated step-count rule (Sec. VI-C; pre-registered before the test) | `thesis_exp/tasarim_kurali/calibrate.py` (seed 12), `validate.py` (seed 13), `rule.py` | `thesis_exp/tasarim_kurali/raw/calibration.json`, `validation.json` |
| Table IV (standardized speeds), shared scattering gains | `scripts/mumiso_standard_speeds.py` (shared gains: `--share_gains --kmh 5.4,10 --tag standard_speeds_shared`) | `results/mumiso_standard_speeds*.json` |
| Coordinate descent with 1–8 sweeps (Sec. VI-A) | `scripts/mumiso_cd_budget.py` | `results/mumiso_cd_budget.json` |
| Table V (periodic re-optimization) | corrected run of `scripts/mumiso_tracking.py` (fractional pilot charging, exact deployment instants); table: `paper/make_tab_tracking_corrected.py` | `thesis_exp/p4/takip_duzeltme/raw/fix1_tp*.json` |
| Fig. 5 (learned update rule vs. Adam) | `scripts/mumiso_unrolled.py` (training), `scripts/mumiso_equal_step.py`, `scripts/mumiso_latency_parity.py`, `scripts/mumiso_latency_repeat.py` | `results/mumiso_equal_step.json`, `results/mumiso_latency_*.json`, `results/mumiso_eqstep_L*.json` |
| Fresh vs. stale precoder (Sec. VI-G) | `scripts/mumiso_beam_staleness.py`, `scripts/mumiso_precoder_vs_step.py` | `results/mumiso_beam_staleness*.json`, `results/mumiso_precoder_vs_step.json` |
| Latencies (Table II, Sec. V-C) | `scripts/mumiso_mobility_latency.py` (one-thread re-measurement: stored result only) | `results/mumiso_mobility_latency.json`, `thesis_exp/infra/raw/mumiso_mobility_latency_rerun.json` |

Table I (literature comparison) contains no computed numbers. Table II (methods and settings) collects
settings from the scripts above and latencies from `results/mumiso_mobility_latency.json`,
`results/mumiso_latency_repeat.json` and the re-measurement file.

Scripts and raw outputs of the additional robustness checks (static-set split, exact-latency evaluation, operation-count and Clarke-channel checks, Section VI-H, OFDM and compiled-code checks of the supplementary material) are available from the authors on request.

## Notes on re-running

- **Latency measurements** must run on an idle machine with one thread; check `cat /proc/loadavg` first.
  Contention is not neutral: it slows the methods by different amounts.
- **Scenario draws are not prefix-stable**: `generate(1000)` is not `generate(2000)[:1000]`. Evaluate a
  trained model with the sample count it was trained with.
- **Learned update rule**: the networks are trained with `scripts/mumiso_unrolled.py` (training logs and
  configurations: `results/mumiso_eqstep_L*.json`). The trained weights (`results/mumiso_eqstep_L*.pt`) are
  not included; they are available from the authors on request. The stored results are the ones reported.
- Latencies were measured on an Intel Xeon CPU at 2.1 GHz with one PyTorch thread (unoptimized Python),
  except the two-thread 1.66 ms Adam step; see Section V and the supplementary material.

## Citation

Please cite the paper above if you use this code. The sine–cosine phase representation is from
S. Savaşçı Şen *et al.*, *Advanced Intelligent Systems*, 2026, doi:10.1002/aisy.70460.

## License

MIT (see `LICENSE`).
