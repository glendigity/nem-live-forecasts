## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6633` (`v3`: 825 · `v4`: 1516 · `v5`: 4292)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,627,352.34` vs AEMO Baseline `A$2,147,300.45` (**+480,051.89**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,577,849.58` vs AEMO Baseline `A$2,101,495.11` (**+476,354.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,622.28` vs AEMO Baseline `A$74,844.18` (**-9,221.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,648,118.56` (`873.7 MWh`) vs AEMO Baseline `A$2,176,378.36` (`800.5 MWh`) (**+471,740.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.50 | 8.91 | -22.6% |
| QLD1 | 10.49 | 7.83 | -25.4% |
| SA1 | 26.23 | 21.46 | -18.2% |
| TAS1 | 18.99 | 13.27 | -30.1% |
| VIC1 | 21.95 | 15.64 | -28.8% |
