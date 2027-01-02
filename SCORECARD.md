## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6619` (`v3`: 825 · `v4`: 1516 · `v5`: 4278)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,622,649.26` vs AEMO Baseline `A$2,147,041.34` (**+475,607.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,573,346.50` vs AEMO Baseline `A$2,101,412.47` (**+471,934.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,287.95` vs AEMO Baseline `A$74,713.48` (**-9,425.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,638,634.44` (`689.3 MWh`) vs AEMO Baseline `A$2,176,125.95` (`637.8 MWh`) (**+462,508.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.52 | 8.91 | -22.6% |
| QLD1 | 10.51 | 7.84 | -25.4% |
| SA1 | 26.10 | 21.24 | -18.6% |
| TAS1 | 18.99 | 13.26 | -30.2% |
| VIC1 | 21.95 | 15.63 | -28.8% |
