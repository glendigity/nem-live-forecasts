## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5263` (`v3`: 825 · `v4`: 1516 · `v5`: 2922)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,123,830.67` vs AEMO Baseline `A$1,745,510.23` (**+378,320.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,401.18` vs AEMO Baseline `A$1,709,247.05` (**+376,154.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,264.12` vs AEMO Baseline `A$58,393.99` (**-7,129.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,123,812.39` (`297.9 MWh`) vs AEMO Baseline `A$1,760,097.63` (`411.3 MWh`) (**+363,714.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.42 | 9.37 | -24.5% |
| QLD1 | 10.52 | 7.90 | -24.9% |
| SA1 | 27.58 | 22.74 | -17.5% |
| TAS1 | 18.78 | 13.06 | -30.5% |
| VIC1 | 22.33 | 16.05 | -28.1% |
