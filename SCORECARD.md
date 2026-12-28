## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5269` (`v3`: 825 · `v4`: 1516 · `v5`: 2928)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,123,830.67` vs AEMO Baseline `A$1,745,510.23` (**+378,320.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,401.18` vs AEMO Baseline `A$1,709,247.05` (**+376,154.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,295.54` vs AEMO Baseline `A$58,425.41` (**-7,129.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,122,770.90` (`297.9 MWh`) vs AEMO Baseline `A$1,759,898.98` (`411.3 MWh`) (**+362,871.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.41 | 9.37 | -24.5% |
| QLD1 | 10.51 | 7.90 | -24.9% |
| SA1 | 27.55 | 22.72 | -17.5% |
| TAS1 | 18.77 | 13.05 | -30.5% |
| VIC1 | 22.31 | 16.04 | -28.1% |
