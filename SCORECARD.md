## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4757` (`v3`: 825 · `v4`: 1516 · `v5`: 2416)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,936,887.72` vs AEMO Baseline `A$1,615,476.61` (**+321,411.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,902,459.13` vs AEMO Baseline `A$1,582,378.57` (**+320,080.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,732.93` vs AEMO Baseline `A$54,916.08` (**-6,183.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,951,192.06` (`842.9 MWh`) vs AEMO Baseline `A$1,637,294.65` (`746.9 MWh`) (**+313,897.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.78 | 9.56 | -25.1% |
| QLD1 | 10.80 | 8.07 | -25.3% |
| SA1 | 29.30 | 24.33 | -17.0% |
| TAS1 | 19.74 | 13.54 | -31.4% |
| VIC1 | 23.69 | 16.99 | -28.3% |
