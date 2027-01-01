## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6486` (`v3`: 825 · `v4`: 1516 · `v5`: 4145)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,569,473.97` vs AEMO Baseline `A$2,106,619.95` (**+462,854.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,521,254.15` vs AEMO Baseline `A$2,061,899.95` (**+459,354.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,008.51` vs AEMO Baseline `A$72,819.36` (**-8,810.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,541.10` (`624.0 MWh`) vs AEMO Baseline `A$2,151,040.33` (`707.8 MWh`) (**+444,500.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.64 | 9.00 | -22.7% |
| QLD1 | 10.66 | 7.95 | -25.4% |
| SA1 | 26.25 | 21.24 | -19.1% |
| TAS1 | 19.08 | 13.34 | -30.1% |
| VIC1 | 22.23 | 15.85 | -28.7% |
