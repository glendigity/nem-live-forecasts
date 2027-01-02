## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6667` (`v3`: 825 · `v4`: 1516 · `v5`: 4326)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,636,981.30` vs AEMO Baseline `A$2,148,335.60` (**+488,645.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,587,198.64` vs AEMO Baseline `A$2,102,330.26` (**+484,868.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,782.49` vs AEMO Baseline `A$75,013.96` (**-9,231.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,468.41` (`847.5 MWh`) vs AEMO Baseline `A$2,205,717.55` (`851.1 MWh`) (**+475,750.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.51 | 8.92 | -22.5% |
| QLD1 | 10.52 | 7.85 | -25.4% |
| SA1 | 26.19 | 21.43 | -18.2% |
| TAS1 | 19.00 | 13.28 | -30.1% |
| VIC1 | 21.90 | 15.60 | -28.8% |
