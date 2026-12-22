## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3774` (`v3`: 825 · `v4`: 1516 · `v5`: 1433)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,315.68` vs AEMO Baseline `A$1,541,639.38` (**+292,676.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,526.64` vs AEMO Baseline `A$1,513,014.40` (**+292,512.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,259.96` vs AEMO Baseline `A$49,296.09` (**-6,036.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,810,444.05` (`28.1 MWh`) vs AEMO Baseline `A$1,528,161.81` (`76.4 MWh`) (**+282,282.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.93 | 10.11 | -27.4% |
| QLD1 | 11.95 | 8.87 | -25.8% |
| SA1 | 35.27 | 29.02 | -17.7% |
| TAS1 | 17.91 | 14.02 | -21.7% |
| VIC1 | 27.42 | 19.51 | -28.9% |
