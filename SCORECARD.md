## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5362` (`v3`: 825 · `v4`: 1516 · `v5`: 3021)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,148,708.22` vs AEMO Baseline `A$1,761,745.41` (**+386,962.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,109,420.67` vs AEMO Baseline `A$1,724,864.10` (**+384,556.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,998.61` vs AEMO Baseline `A$59,182.97` (**-7,184.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,143,526.91` (`355.7 MWh`) vs AEMO Baseline `A$1,781,639.94` (`479.6 MWh`) (**+361,886.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.38 | -24.1% |
| QLD1 | 10.55 | 7.95 | -24.6% |
| SA1 | 28.11 | 22.66 | -19.4% |
| TAS1 | 18.62 | 12.97 | -30.3% |
| VIC1 | 22.10 | 15.92 | -28.0% |
