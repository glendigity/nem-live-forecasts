## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5043` (`v3`: 825 · `v4`: 1516 · `v5`: 2702)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,025,427.44` vs AEMO Baseline `A$1,680,020.35` (**+345,407.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,988,388.23` vs AEMO Baseline `A$1,644,682.44` (**+343,705.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,383.95` vs AEMO Baseline `A$56,861.38` (**-6,477.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,059,279.67` (`980.6 MWh`) vs AEMO Baseline `A$1,717,148.23` (`929.5 MWh`) (**+342,131.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.60 | 9.49 | -24.7% |
| QLD1 | 10.69 | 8.01 | -25.1% |
| SA1 | 28.14 | 23.35 | -17.0% |
| TAS1 | 19.14 | 13.28 | -30.7% |
| VIC1 | 22.79 | 16.42 | -28.0% |
