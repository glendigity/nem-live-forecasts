## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6492` (`v3`: 825 · `v4`: 1516 · `v5`: 4151)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,570,738.30` vs AEMO Baseline `A$2,107,286.95` (**+463,451.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,522,501.82` vs AEMO Baseline `A$2,062,558.61` (**+459,943.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,017.86` vs AEMO Baseline `A$72,828.74` (**-8,810.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,596,056.76` (`605.9 MWh`) vs AEMO Baseline `A$2,151,886.77` (`698.8 MWh`) (**+444,169.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.64 | 9.00 | -22.7% |
| QLD1 | 10.65 | 7.95 | -25.4% |
| SA1 | 26.23 | 21.22 | -19.1% |
| TAS1 | 19.07 | 13.34 | -30.1% |
| VIC1 | 22.21 | 15.84 | -28.7% |
