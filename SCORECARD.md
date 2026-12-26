## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4797` (`v3`: 825 · `v4`: 1516 · `v5`: 2456)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,938,966.54` vs AEMO Baseline `A$1,619,980.81` (**+318,985.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,904,167.36` vs AEMO Baseline `A$1,586,466.10` (**+317,701.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,054.42` vs AEMO Baseline `A$55,234.04` (**-6,179.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,990,975.41` (`967.2 MWh`) vs AEMO Baseline `A$1,669,906.62` (`830.0 MWh`) (**+321,068.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.81 | 9.59 | -25.1% |
| QLD1 | 10.84 | 8.10 | -25.2% |
| SA1 | 29.16 | 24.21 | -17.0% |
| TAS1 | 19.76 | 13.55 | -31.4% |
| VIC1 | 23.61 | 16.95 | -28.2% |
