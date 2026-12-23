## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4100` (`v3`: 825 · `v4`: 1516 · `v5`: 1759)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,857,691.26` vs AEMO Baseline `A$1,558,156.11` (**+299,535.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,827,074.11` vs AEMO Baseline `A$1,527,890.83` (**+299,183.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,275.17` vs AEMO Baseline `A$51,389.18` (**-6,114.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,854,051.14` (`432.5 MWh`) vs AEMO Baseline `A$1,564,425.12` (`357.5 MWh`) (**+289,626.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.47 | 9.90 | -26.5% |
| QLD1 | 11.58 | 8.62 | -25.5% |
| SA1 | 32.89 | 27.17 | -17.4% |
| TAS1 | 19.50 | 13.81 | -29.2% |
| VIC1 | 25.60 | 18.35 | -28.3% |
