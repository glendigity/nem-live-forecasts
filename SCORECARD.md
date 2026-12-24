## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4381` (`v3`: 825 · `v4`: 1516 · `v5`: 2040)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,890,343.10` vs AEMO Baseline `A$1,583,159.54` (**+307,183.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,857,980.03` vs AEMO Baseline `A$1,551,718.85` (**+306,261.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,644.92` vs AEMO Baseline `A$52,769.56` (**-6,124.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,893,779.66` (`303.5 MWh`) vs AEMO Baseline `A$1,592,923.67` (`255.6 MWh`) (**+300,855.98**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.18 | 9.75 | -26.1% |
| QLD1 | 11.38 | 8.46 | -25.7% |
| SA1 | 31.41 | 26.01 | -17.2% |
| TAS1 | 19.14 | 13.63 | -28.8% |
| VIC1 | 24.68 | 17.76 | -28.0% |
