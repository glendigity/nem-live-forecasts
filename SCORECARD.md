## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4335` (`v3`: 825 · `v4`: 1516 · `v5`: 1994)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,646.60` vs AEMO Baseline `A$1,579,680.90` (**+306,965.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,508.53` vs AEMO Baseline `A$1,548,590.21` (**+305,918.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,488.04` vs AEMO Baseline `A$52,639.92` (**-6,151.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,527.40` (`514.1 MWh`) vs AEMO Baseline `A$1,594,729.90` (`601.8 MWh`) (**+300,797.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.26 | 9.80 | -26.1% |
| QLD1 | 11.45 | 8.50 | -25.8% |
| SA1 | 31.68 | 26.23 | -17.2% |
| TAS1 | 19.26 | 13.71 | -28.8% |
| VIC1 | 24.86 | 17.89 | -28.0% |
