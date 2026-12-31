## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6295` (`v3`: 825 · `v4`: 1516 · `v5`: 3954)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,510,353.45` vs AEMO Baseline `A$2,079,609.29` (**+430,744.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,463,333.41` vs AEMO Baseline `A$2,035,749.09` (**+427,584.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,928.31` vs AEMO Baseline `A$71,810.03` (**-8,881.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,526,261.72` (`270.3 MWh`) vs AEMO Baseline `A$2,107,559.12` (`383.3 MWh`) (**+418,702.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 9.16 | -22.7% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.36 | 21.39 | -18.9% |
| TAS1 | 19.38 | 13.49 | -30.4% |
| VIC1 | 22.48 | 16.15 | -28.2% |
