## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6266` (`v3`: 825 · `v4`: 1516 · `v5`: 3925)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,490,079.98` vs AEMO Baseline `A$2,060,849.05` (**+429,230.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,443,559.74` vs AEMO Baseline `A$2,017,380.52` (**+426,179.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,663.41` vs AEMO Baseline `A$71,614.55` (**-8,951.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,499,157.17` (`411.1 MWh`) vs AEMO Baseline `A$2,096,477.17` (`590.8 MWh`) (**+402,680.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.15 | -22.8% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.39 | 21.44 | -18.7% |
| TAS1 | 19.40 | 13.49 | -30.5% |
| VIC1 | 22.53 | 16.19 | -28.1% |
