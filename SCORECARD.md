## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6310` (`v3`: 825 · `v4`: 1516 · `v5`: 3969)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,522,462.33` vs AEMO Baseline `A$2,091,088.06` (**+431,374.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,475,242.29` vs AEMO Baseline `A$2,047,004.34` (**+428,237.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,995.74` vs AEMO Baseline `A$71,873.49` (**-8,877.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,538,238.02` (`438.0 MWh`) vs AEMO Baseline `A$2,118,877.82` (`505.8 MWh`) (**+419,360.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.83 | 9.15 | -22.7% |
| QLD1 | 10.85 | 8.07 | -25.6% |
| SA1 | 26.34 | 21.37 | -18.9% |
| TAS1 | 19.37 | 13.50 | -30.3% |
| VIC1 | 22.44 | 16.12 | -28.2% |
