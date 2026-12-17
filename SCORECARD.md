## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2445` (`v3`: 825 · `v4`: 1516 · `v5`: 104)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,965.09` vs AEMO Baseline `A$952,387.89` (**+227,577.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,990.46` vs AEMO Baseline `A$934,117.65` (**+227,872.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,854.80` vs AEMO Baseline `A$34,711.68` (**-4,856.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,170,349.76` (`105.5 MWh`) vs AEMO Baseline `A$954,905.03` (`263.3 MWh`) (**+215,444.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.58 | 11.33 | -31.6% |
| QLD1 | 14.47 | 10.62 | -26.6% |
| SA1 | 43.31 | 36.43 | -15.9% |
| TAS1 | 15.73 | 12.12 | -22.9% |
| VIC1 | 15.94 | 12.82 | -19.6% |
