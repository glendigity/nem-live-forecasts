## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3031` (`v3`: 825 · `v4`: 1516 · `v5`: 690)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,743.53` vs AEMO Baseline `A$1,074,334.63` (**+229,408.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,857.58` vs AEMO Baseline `A$1,052,352.90` (**+229,504.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,616.54` vs AEMO Baseline `A$38,776.68` (**-5,160.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,348.97` (`308.2 MWh`) vs AEMO Baseline `A$1,088,613.73` (`294.7 MWh`) (**+229,735.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.42 | 10.94 | -29.1% |
| QLD1 | 13.30 | 9.85 | -26.0% |
| SA1 | 36.66 | 30.94 | -15.6% |
| TAS1 | 14.58 | 11.59 | -20.6% |
| VIC1 | 15.12 | 12.27 | -18.9% |
