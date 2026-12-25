## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4528` (`v3`: 825 · `v4`: 1516 · `v5`: 2187)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,885.70` vs AEMO Baseline `A$1,598,157.26` (**+307,728.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,756.95` vs AEMO Baseline `A$1,566,015.11` (**+306,741.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,811.08` vs AEMO Baseline `A$53,937.37` (**-6,126.29**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,933,497.74` (`892.4 MWh`) vs AEMO Baseline `A$1,625,588.87` (`768.6 MWh`) (**+307,908.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.84 | -25.2% |
| QLD1 | 11.16 | 8.32 | -25.4% |
| SA1 | 30.60 | 25.39 | -17.0% |
| TAS1 | 19.44 | 13.77 | -29.2% |
| VIC1 | 24.75 | 17.72 | -28.4% |
