## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6509` (`v3`: 825 · `v4`: 1516 · `v5`: 4168)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,574,802.31` vs AEMO Baseline `A$2,109,283.16` (**+465,519.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,526,507.49` vs AEMO Baseline `A$2,064,529.83` (**+461,977.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,314.02` vs AEMO Baseline `A$73,127.90` (**-8,813.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,442.15` (`542.6 MWh`) vs AEMO Baseline `A$2,151,762.08` (`671.6 MWh`) (**+443,680.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.61 | 8.98 | -22.7% |
| QLD1 | 10.64 | 7.93 | -25.4% |
| SA1 | 26.18 | 21.18 | -19.1% |
| TAS1 | 19.05 | 13.32 | -30.1% |
| VIC1 | 22.18 | 15.81 | -28.7% |
