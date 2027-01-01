## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6560` (`v3`: 825 · `v4`: 1516 · `v5`: 4219)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,603,593.05` vs AEMO Baseline `A$2,132,498.57` (**+471,094.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,554,565.55` vs AEMO Baseline `A$2,087,170.23` (**+467,395.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,010.76` vs AEMO Baseline `A$74,495.57` (**-9,484.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,619,612.31` (`435.5 MWh`) vs AEMO Baseline `A$2,161,606.99` (`399.1 MWh`) (**+458,005.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 8.96 | -22.7% |
| QLD1 | 10.60 | 7.90 | -25.5% |
| SA1 | 26.08 | 21.10 | -19.1% |
| TAS1 | 18.97 | 13.27 | -30.1% |
| VIC1 | 22.07 | 15.73 | -28.8% |
