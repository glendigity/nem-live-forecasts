## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6677` (`v3`: 825 · `v4`: 1516 · `v5`: 4336)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,638,225.52` vs AEMO Baseline `A$2,149,009.19` (**+489,216.33**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,588,426.18` vs AEMO Baseline `A$2,102,995.51` (**+485,430.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,798.23` vs AEMO Baseline `A$75,029.78` (**-9,231.55**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,682,733.08` (`829.4 MWh`) vs AEMO Baseline `A$2,206,827.73` (`842.0 MWh`) (**+475,905.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.50 | 8.91 | -22.5% |
| QLD1 | 10.52 | 7.84 | -25.4% |
| SA1 | 26.16 | 21.40 | -18.2% |
| TAS1 | 18.97 | 13.27 | -30.1% |
| VIC1 | 21.87 | 15.58 | -28.8% |
