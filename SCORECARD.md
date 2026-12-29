## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5617` (`v3`: 825 · `v4`: 1516 · `v5`: 3276)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,324,157.13` vs AEMO Baseline `A$1,914,452.33` (**+409,704.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,282,042.80` vs AEMO Baseline `A$1,874,971.50` (**+407,071.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,558.96` vs AEMO Baseline `A$63,532.06` (**-7,973.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,306,094.91` (`294.7 MWh`) vs AEMO Baseline `A$1,933,818.35` (`464.4 MWh`) (**+372,276.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.23 | 9.32 | -23.8% |
| QLD1 | 10.72 | 8.02 | -25.2% |
| SA1 | 27.74 | 22.38 | -19.3% |
| TAS1 | 19.60 | 13.59 | -30.6% |
| VIC1 | 24.07 | 17.41 | -27.7% |
