## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4130` (`v3`: 825 · `v4`: 1516 · `v5`: 1789)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,860,013.54` vs AEMO Baseline `A$1,561,705.23` (**+298,308.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,829,078.62` vs AEMO Baseline `A$1,531,305.37` (**+297,773.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,467.04` vs AEMO Baseline `A$51,608.30` (**-6,141.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,874,210.94` (`350.5 MWh`) vs AEMO Baseline `A$1,582,530.24` (`261.7 MWh`) (**+291,680.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.46 | 9.88 | -26.6% |
| QLD1 | 11.56 | 8.62 | -25.4% |
| SA1 | 32.98 | 27.25 | -17.4% |
| TAS1 | 19.53 | 13.77 | -29.5% |
| VIC1 | 25.45 | 18.24 | -28.3% |
