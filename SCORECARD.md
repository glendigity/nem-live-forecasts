## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3607` (`v3`: 825 · `v4`: 1516 · `v5`: 1266)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,518,621.89` vs AEMO Baseline `A$1,270,072.23` (**+248,549.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,492,328.98` vs AEMO Baseline `A$1,243,877.37` (**+248,451.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,263.62` vs AEMO Baseline `A$45,222.12` (**-5,958.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,540,038.52` (`508.0 MWh`) vs AEMO Baseline `A$1,281,761.04` (`339.2 MWh`) (**+258,277.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.30 | 10.28 | -28.1% |
| QLD1 | 12.22 | 9.05 | -25.9% |
| SA1 | 33.55 | 27.62 | -17.7% |
| TAS1 | 16.58 | 12.72 | -23.3% |
| VIC1 | 18.48 | 13.33 | -27.9% |
