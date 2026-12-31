## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6236` (`v3`: 825 · `v4`: 1516 · `v5`: 3895)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,464,217.19` vs AEMO Baseline `A$2,043,489.53` (**+420,727.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,418,038.61` vs AEMO Baseline `A$2,000,262.66` (**+417,775.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,421.19` vs AEMO Baseline `A$71,279.97` (**-8,858.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,506,675.08` (`781.7 MWh`) vs AEMO Baseline `A$2,104,378.25` (`852.9 MWh`) (**+402,296.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 9.17 | -22.7% |
| QLD1 | 10.88 | 8.10 | -25.5% |
| SA1 | 26.47 | 21.52 | -18.7% |
| TAS1 | 19.44 | 13.52 | -30.5% |
| VIC1 | 22.59 | 16.24 | -28.1% |
