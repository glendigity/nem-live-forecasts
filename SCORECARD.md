## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5815` (`v3`: 825 · `v4`: 1516 · `v5`: 3474)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,331,621.70` vs AEMO Baseline `A$1,942,850.96` (**+388,770.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,288,606.97` vs AEMO Baseline `A$1,902,585.84` (**+386,021.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$57,741.39` vs AEMO Baseline `A$66,346.13` (**-8,604.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,339,202.01` (`312.5 MWh`) vs AEMO Baseline `A$1,956,601.40` (`256.0 MWh`) (**+382,600.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.25 | -23.2% |
| QLD1 | 10.73 | 8.04 | -25.0% |
| SA1 | 27.35 | 22.11 | -19.2% |
| TAS1 | 20.00 | 13.68 | -31.6% |
| VIC1 | 23.58 | 16.94 | -28.1% |
