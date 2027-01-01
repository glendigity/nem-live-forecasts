## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6538` (`v3`: 825 · `v4`: 1516 · `v5`: 4197)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,597,315.79` vs AEMO Baseline `A$2,125,591.65` (**+471,724.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,548,557.00` vs AEMO Baseline `A$2,080,496.64` (**+468,060.36**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,923.79` vs AEMO Baseline `A$74,407.68` (**-9,483.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,613,231.23` (`223.3 MWh`) vs AEMO Baseline `A$2,154,825.18` (`367.9 MWh`) (**+458,406.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.63 | 8.97 | -22.8% |
| QLD1 | 10.63 | 7.92 | -25.5% |
| SA1 | 26.11 | 21.11 | -19.2% |
| TAS1 | 19.01 | 13.29 | -30.1% |
| VIC1 | 22.13 | 15.77 | -28.7% |
