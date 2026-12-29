## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5747` (`v3`: 825 · `v4`: 1516 · `v5`: 3406)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,049.71` vs AEMO Baseline `A$1,944,821.01` (**+390,228.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,202.93` vs AEMO Baseline `A$1,904,628.39` (**+387,574.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,447.89` vs AEMO Baseline `A$65,038.85` (**-8,590.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,330,209.40` (`254.7 MWh`) vs AEMO Baseline `A$1,948,769.51` (`234.3 MWh`) (**+381,439.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.10 | 9.24 | -23.7% |
| QLD1 | 10.76 | 8.07 | -25.0% |
| SA1 | 27.36 | 22.12 | -19.2% |
| TAS1 | 20.01 | 13.77 | -31.2% |
| VIC1 | 23.79 | 17.09 | -28.1% |
