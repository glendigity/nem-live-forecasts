## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5498` (`v3`: 825 · `v4`: 1516 · `v5`: 3157)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,192,324.48` vs AEMO Baseline `A$1,817,086.06` (**+375,238.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,152,070.78` vs AEMO Baseline `A$1,779,394.01` (**+372,676.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,494.15` vs AEMO Baseline `A$59,771.84` (**-7,277.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,165,314.01` (`334.2 MWh`) vs AEMO Baseline `A$1,797,093.43` (`255.8 MWh`) (**+368,220.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.23 | 9.28 | -24.1% |
| QLD1 | 10.43 | 7.89 | -24.4% |
| SA1 | 28.02 | 22.64 | -19.2% |
| TAS1 | 18.82 | 13.04 | -30.7% |
| VIC1 | 21.98 | 15.85 | -27.9% |
