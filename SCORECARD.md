## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6006` (`v3`: 825 · `v4`: 1516 · `v5`: 3665)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,401,236.98` vs AEMO Baseline `A$1,993,398.39` (**+407,838.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,356,724.28` vs AEMO Baseline `A$1,951,795.21` (**+404,929.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,705.21` vs AEMO Baseline `A$69,506.03` (**-8,800.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,125.74` (`301.5 MWh`) vs AEMO Baseline `A$2,002,659.20` (`314.1 MWh`) (**+395,466.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.05 | 9.25 | -23.2% |
| QLD1 | 10.98 | 8.15 | -25.7% |
| SA1 | 26.76 | 21.63 | -19.2% |
| TAS1 | 19.78 | 13.57 | -31.4% |
| VIC1 | 23.12 | 16.61 | -28.2% |
