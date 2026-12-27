## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5008` (`v3`: 825 · `v4`: 1516 · `v5`: 2667)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,021,665.43` vs AEMO Baseline `A$1,676,009.36` (**+345,656.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,095.91` vs AEMO Baseline `A$1,641,381.51` (**+343,714.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,748.27` vs AEMO Baseline `A$56,191.43` (**-6,443.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,042,945.02` (`681.3 MWh`) vs AEMO Baseline `A$1,697,560.12` (`458.8 MWh`) (**+345,384.90**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.51 | 9.41 | -24.8% |
| QLD1 | 10.59 | 7.92 | -25.2% |
| SA1 | 28.29 | 23.45 | -17.1% |
| TAS1 | 19.17 | 13.23 | -31.0% |
| VIC1 | 22.87 | 16.45 | -28.1% |
