## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6638` (`v3`: 825 · `v4`: 1516 · `v5`: 4297)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,628,587.41` vs AEMO Baseline `A$2,147,501.15` (**+481,086.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,578,997.88` vs AEMO Baseline `A$2,101,645.80` (**+477,352.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,652.41` vs AEMO Baseline `A$74,880.90` (**-9,228.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,644,650.29` (`953.7 MWh`) vs AEMO Baseline `A$2,176,526.70` (`846.5 MWh`) (**+468,123.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.50 | 8.92 | -22.5% |
| QLD1 | 10.50 | 7.84 | -25.3% |
| SA1 | 26.26 | 21.50 | -18.1% |
| TAS1 | 19.01 | 13.28 | -30.1% |
| VIC1 | 21.94 | 15.63 | -28.7% |
