## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5549` (`v3`: 825 · `v4`: 1516 · `v5`: 3208)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,216,154.67` vs AEMO Baseline `A$1,843,346.97` (**+372,807.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,175,414.70` vs AEMO Baseline `A$1,805,128.40` (**+370,286.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$53,571.82` vs AEMO Baseline `A$61,111.91` (**-7,540.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,225,398.95` (`381.2 MWh`) vs AEMO Baseline `A$1,855,725.39` (`284.8 MWh`) (**+369,673.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.18 | 9.27 | -23.9% |
| QLD1 | 10.41 | 7.87 | -24.4% |
| SA1 | 27.84 | 22.50 | -19.2% |
| TAS1 | 19.21 | 13.28 | -30.9% |
| VIC1 | 22.65 | 16.25 | -28.3% |
