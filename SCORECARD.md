## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4941` (`v3`: 825 · `v4`: 1516 · `v5`: 2600)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,019,956.11` vs AEMO Baseline `A$1,676,347.41` (**+343,608.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,984,167.73` vs AEMO Baseline `A$1,642,111.23` (**+342,056.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,428.88` vs AEMO Baseline `A$55,818.22` (**-6,389.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,028,852.68` (`28.0 MWh`) vs AEMO Baseline `A$1,693,761.86` (`131.1 MWh`) (**+335,090.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.64 | 9.48 | -25.0% |
| QLD1 | 10.71 | 8.00 | -25.3% |
| SA1 | 28.60 | 23.72 | -17.1% |
| TAS1 | 19.35 | 13.32 | -31.2% |
| VIC1 | 23.14 | 16.63 | -28.1% |
