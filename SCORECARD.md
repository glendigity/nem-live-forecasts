## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6498` (`v3`: 825 · `v4`: 1516 · `v5`: 4157)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,571,401.10` vs AEMO Baseline `A$2,107,286.95` (**+464,114.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,523,156.28` vs AEMO Baseline `A$2,062,558.61` (**+460,597.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,062.79` vs AEMO Baseline `A$72,876.33` (**-8,813.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,883.42` (`596.9 MWh`) vs AEMO Baseline `A$2,151,870.17` (`698.8 MWh`) (**+444,013.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.63 | 8.99 | -22.7% |
| QLD1 | 10.65 | 7.94 | -25.4% |
| SA1 | 26.21 | 21.20 | -19.1% |
| TAS1 | 19.06 | 13.33 | -30.1% |
| VIC1 | 22.20 | 15.83 | -28.7% |
