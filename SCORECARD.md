## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3037` (`v3`: 825 · `v4`: 1516 · `v5`: 696)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,743.53` vs AEMO Baseline `A$1,074,956.50` (**+228,787.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,857.58` vs AEMO Baseline `A$1,052,941.44` (**+228,916.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,656.02` vs AEMO Baseline `A$38,816.14` (**-5,160.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,388.45` (`308.2 MWh`) vs AEMO Baseline `A$1,089,241.72` (`325.4 MWh`) (**+229,146.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.39 | 10.92 | -29.0% |
| QLD1 | 13.28 | 9.84 | -25.9% |
| SA1 | 36.59 | 30.88 | -15.6% |
| TAS1 | 14.58 | 11.58 | -20.6% |
| VIC1 | 15.12 | 12.26 | -18.9% |
