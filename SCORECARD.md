## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2955` (`v3`: 825 · `v4`: 1516 · `v5`: 614)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,296,436.72` vs AEMO Baseline `A$1,054,058.84` (**+242,377.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,275,169.33` vs AEMO Baseline `A$1,032,643.78` (**+242,525.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,074.37` vs AEMO Baseline `A$38,162.64` (**-5,088.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,290,915.43` (`260.1 MWh`) vs AEMO Baseline `A$1,077,168.60` (`591.6 MWh`) (**+213,746.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.58 | 11.02 | -29.3% |
| QLD1 | 13.46 | 9.95 | -26.1% |
| SA1 | 37.46 | 31.58 | -15.7% |
| TAS1 | 14.76 | 11.73 | -20.5% |
| VIC1 | 15.24 | 12.41 | -18.5% |
