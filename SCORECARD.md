## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6012` (`v3`: 825 · `v4`: 1516 · `v5`: 3671)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,407,259.09` vs AEMO Baseline `A$1,997,927.40` (**+409,331.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,362,654.72` vs AEMO Baseline `A$1,956,282.56` (**+406,372.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,756.73` vs AEMO Baseline `A$69,574.72` (**-8,817.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,401,348.43` (`235.5 MWh`) vs AEMO Baseline `A$2,006,823.41` (`268.9 MWh`) (**+394,525.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.05 | 9.25 | -23.3% |
| QLD1 | 10.97 | 8.15 | -25.8% |
| SA1 | 26.74 | 21.61 | -19.2% |
| TAS1 | 19.77 | 13.57 | -31.3% |
| VIC1 | 23.11 | 16.59 | -28.2% |
