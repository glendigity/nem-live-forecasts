## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3027` (`v3`: 825 · `v4`: 1516 · `v5`: 686)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,743.53` vs AEMO Baseline `A$1,074,334.63` (**+229,408.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,857.58` vs AEMO Baseline `A$1,052,352.90` (**+229,504.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,588.87` vs AEMO Baseline `A$38,748.97` (**-5,160.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,267.59` (`308.2 MWh`) vs AEMO Baseline `A$1,088,703.26` (`294.7 MWh`) (**+229,564.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.43 | 10.94 | -29.1% |
| QLD1 | 13.32 | 9.86 | -26.0% |
| SA1 | 36.70 | 30.98 | -15.6% |
| TAS1 | 14.59 | 11.59 | -20.6% |
| VIC1 | 15.13 | 12.28 | -18.9% |
