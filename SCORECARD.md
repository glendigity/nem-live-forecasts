## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3629` (`v3`: 825 · `v4`: 1516 · `v5`: 1288)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,525,845.84` vs AEMO Baseline `A$1,275,638.55` (**+250,207.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,499,391.26` vs AEMO Baseline `A$1,249,265.35` (**+250,125.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,405.83` vs AEMO Baseline `A$45,370.10` (**-5,964.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,541,799.92` (`416.3 MWh`) vs AEMO Baseline `A$1,284,917.90` (`262.8 MWh`) (**+256,882.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.24 | 10.26 | -28.0% |
| QLD1 | 12.18 | 9.02 | -25.9% |
| SA1 | 33.45 | 27.50 | -17.8% |
| TAS1 | 16.64 | 12.77 | -23.2% |
| VIC1 | 18.54 | 13.38 | -27.8% |
