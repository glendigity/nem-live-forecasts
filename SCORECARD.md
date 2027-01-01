## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6565` (`v3`: 825 · `v4`: 1516 · `v5`: 4224)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,606,801.63` vs AEMO Baseline `A$2,135,634.48` (**+471,167.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,557,732.47` vs AEMO Baseline `A$2,090,256.15` (**+467,476.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,044.06` vs AEMO Baseline `A$74,526.64` (**-9,482.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,622,838.58` (`473.9 MWh`) vs AEMO Baseline `A$2,164,669.83` (`428.5 MWh`) (**+458,168.75**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.59 | 8.96 | -22.7% |
| QLD1 | 10.59 | 7.89 | -25.5% |
| SA1 | 26.07 | 21.09 | -19.1% |
| TAS1 | 18.95 | 13.26 | -30.0% |
| VIC1 | 22.06 | 15.71 | -28.8% |
