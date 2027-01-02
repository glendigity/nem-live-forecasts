## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6593` (`v3`: 825 · `v4`: 1516 · `v5`: 4252)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,618,691.29` vs AEMO Baseline `A$2,141,502.48` (**+477,188.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,569,488.52` vs AEMO Baseline `A$2,096,015.28` (**+473,473.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,200.62` vs AEMO Baseline `A$74,642.47` (**-9,441.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,634,689.14` (`597.1 MWh`) vs AEMO Baseline `A$2,170,657.74` (`507.1 MWh`) (**+464,031.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.56 | 8.94 | -22.7% |
| QLD1 | 10.55 | 7.86 | -25.5% |
| SA1 | 26.02 | 21.08 | -19.0% |
| TAS1 | 18.95 | 13.24 | -30.1% |
| VIC1 | 22.00 | 15.66 | -28.8% |
