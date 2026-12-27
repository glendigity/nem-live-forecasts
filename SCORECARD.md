## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5165` (`v3`: 825 · `v4`: 1516 · `v5`: 2824)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,095,883.95` vs AEMO Baseline `A$1,723,194.10` (**+372,689.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,058,118.25` vs AEMO Baseline `A$1,687,447.59` (**+370,670.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,952.36` vs AEMO Baseline `A$57,911.48` (**-6,959.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,086,936.09` (`298.8 MWh`) vs AEMO Baseline `A$1,746,488.53` (`503.5 MWh`) (**+340,447.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.49 | 9.42 | -24.6% |
| QLD1 | 10.58 | 7.95 | -24.9% |
| SA1 | 27.79 | 23.05 | -17.1% |
| TAS1 | 18.93 | 13.14 | -30.6% |
| VIC1 | 22.51 | 16.24 | -27.9% |
