## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5305` (`v3`: 825 · `v4`: 1516 · `v5`: 2964)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,103,323.77` vs AEMO Baseline `A$1,735,796.22` (**+367,527.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,064,446.25` vs AEMO Baseline `A$1,699,189.91` (**+365,256.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,714.06` vs AEMO Baseline `A$58,844.25` (**-7,130.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,133,078.67` (`694.2 MWh`) vs AEMO Baseline `A$1,771,792.53` (`660.8 MWh`) (**+361,286.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.38 | 9.38 | -24.2% |
| QLD1 | 10.47 | 7.87 | -24.8% |
| SA1 | 28.16 | 22.76 | -19.2% |
| TAS1 | 18.71 | 13.01 | -30.4% |
| VIC1 | 22.23 | 15.98 | -28.1% |
