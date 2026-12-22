## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3686` (`v3`: 825 · `v4`: 1516 · `v5`: 1345)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,640,947.73` vs AEMO Baseline `A$1,362,343.15` (**+278,604.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,613,383.50` vs AEMO Baseline `A$1,334,770.67` (**+278,612.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,027.30` vs AEMO Baseline `A$48,019.10` (**-5,991.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,694,755.95` (`804.7 MWh`) vs AEMO Baseline `A$1,411,771.76` (`733.1 MWh`) (**+282,984.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.12 | 10.23 | -27.5% |
| QLD1 | 12.08 | 8.98 | -25.7% |
| SA1 | 35.33 | 29.13 | -17.5% |
| TAS1 | 17.65 | 13.67 | -22.5% |
| VIC1 | 22.35 | 16.35 | -26.8% |
