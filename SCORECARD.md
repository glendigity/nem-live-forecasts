## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2467` (`v3`: 825 · `v4`: 1516 · `v5`: 126)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,042.14` vs AEMO Baseline `A$952,915.59` (**+224,126.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,158,943.13` vs AEMO Baseline `A$934,528.68` (**+224,414.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,977.90` vs AEMO Baseline `A$34,848.35` (**-4,870.45**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,176,864.75` (`87.7 MWh`) vs AEMO Baseline `A$959,931.69` (`153.5 MWh`) (**+216,933.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.48 | 11.30 | -31.4% |
| QLD1 | 14.37 | 10.56 | -26.6% |
| SA1 | 43.10 | 36.24 | -15.9% |
| TAS1 | 15.61 | 12.05 | -22.8% |
| VIC1 | 15.87 | 12.75 | -19.7% |
