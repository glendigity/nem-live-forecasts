## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6504` (`v3`: 825 · `v4`: 1516 · `v5`: 4163)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,572,093.74` vs AEMO Baseline `A$2,107,979.58` (**+464,114.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,523,840.58` vs AEMO Baseline `A$2,063,242.92` (**+460,597.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,176.14` vs AEMO Baseline `A$72,989.69` (**-8,813.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,597,384.21` (`587.8 MWh`) vs AEMO Baseline `A$2,154,229.22` (`689.7 MWh`) (**+443,154.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.62 | 8.99 | -22.7% |
| QLD1 | 10.64 | 7.94 | -25.4% |
| SA1 | 26.20 | 21.19 | -19.1% |
| TAS1 | 19.05 | 13.32 | -30.1% |
| VIC1 | 22.19 | 15.82 | -28.7% |
