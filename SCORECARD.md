## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2943` (`v3`: 825 · `v4`: 1516 · `v5`: 602)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,293,802.32` vs AEMO Baseline `A$1,052,960.27` (**+240,842.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,272,592.01` vs AEMO Baseline `A$1,031,561.88` (**+241,030.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,041.23` vs AEMO Baseline `A$38,088.76` (**-5,047.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,293,474.96` (`305.3 MWh`) vs AEMO Baseline `A$1,076,182.81` (`609.7 MWh`) (**+217,292.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.63 | 11.05 | -29.3% |
| QLD1 | 13.51 | 9.98 | -26.1% |
| SA1 | 37.59 | 31.68 | -15.7% |
| TAS1 | 14.79 | 11.76 | -20.5% |
| VIC1 | 15.24 | 12.42 | -18.5% |
