## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3294` (`v3`: 825 · `v4`: 1516 · `v5`: 953)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,386,589.67` vs AEMO Baseline `A$1,131,116.01` (**+255,473.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,363,020.75` vs AEMO Baseline `A$1,107,639.07` (**+255,381.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,991.73` vs AEMO Baseline `A$42,772.30` (**-5,780.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,393,263.21` (`127.0 MWh`) vs AEMO Baseline `A$1,145,439.07` (`182.9 MWh`) (**+247,824.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.75 | 10.52 | -28.7% |
| QLD1 | 12.66 | 9.42 | -25.6% |
| SA1 | 34.58 | 29.08 | -15.9% |
| TAS1 | 14.90 | 11.60 | -22.1% |
| VIC1 | 15.83 | 12.18 | -23.0% |
