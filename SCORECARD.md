## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6102` (`v3`: 825 · `v4`: 1516 · `v5`: 3761)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,438,416.28` vs AEMO Baseline `A$2,036,260.51` (**+402,155.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,392,815.19` vs AEMO Baseline `A$1,993,412.61` (**+399,402.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,299.61` vs AEMO Baseline `A$70,117.80` (**-8,818.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,470,770.27` (`734.2 MWh`) vs AEMO Baseline `A$2,074,823.12` (`787.8 MWh`) (**+395,947.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.23 | -22.9% |
| QLD1 | 10.98 | 8.16 | -25.7% |
| SA1 | 26.68 | 21.67 | -18.8% |
| TAS1 | 19.73 | 13.67 | -30.7% |
| VIC1 | 22.92 | 16.47 | -28.2% |
