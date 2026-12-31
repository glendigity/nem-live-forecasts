## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6278` (`v3`: 825 · `v4`: 1516 · `v5`: 3937)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,506,657.40` vs AEMO Baseline `A$2,076,353.44` (**+430,303.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,459,878.83` vs AEMO Baseline `A$2,032,651.58` (**+427,227.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,674.60` vs AEMO Baseline `A$71,618.11` (**-8,943.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,513,519.53` (`130.9 MWh`) vs AEMO Baseline `A$2,100,104.51` (`337.7 MWh`) (**+413,415.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 9.16 | -22.8% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.36 | 21.42 | -18.7% |
| TAS1 | 19.38 | 13.48 | -30.5% |
| VIC1 | 22.51 | 16.17 | -28.2% |
