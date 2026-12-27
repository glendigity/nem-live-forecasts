## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5124` (`v3`: 825 · `v4`: 1516 · `v5`: 2783)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,066,636.11` vs AEMO Baseline `A$1,705,265.71` (**+361,370.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,029,118.97` vs AEMO Baseline `A$1,669,652.53` (**+359,466.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,661.36` vs AEMO Baseline `A$57,184.83` (**-6,523.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,089,877.01` (`551.7 MWh`) vs AEMO Baseline `A$1,746,764.25` (`648.1 MWh`) (**+343,112.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.43 | -24.7% |
| QLD1 | 10.62 | 7.97 | -25.0% |
| SA1 | 27.88 | 23.14 | -17.0% |
| TAS1 | 18.99 | 13.18 | -30.6% |
| VIC1 | 22.59 | 16.29 | -27.9% |
