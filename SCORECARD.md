## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5386` (`v3`: 825 · `v4`: 1516 · `v5`: 3045)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,164,766.06` vs AEMO Baseline `A$1,778,338.82` (**+386,427.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,125,331.01` vs AEMO Baseline `A$1,741,299.18` (**+384,031.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,035.49` vs AEMO Baseline `A$59,254.48` (**-7,218.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,145,492.80` (`229.2 MWh`) vs AEMO Baseline `A$1,781,716.43` (`341.3 MWh`) (**+363,776.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.34 | 9.36 | -24.2% |
| QLD1 | 10.52 | 7.94 | -24.5% |
| SA1 | 28.03 | 22.59 | -19.4% |
| TAS1 | 18.56 | 12.94 | -30.3% |
| VIC1 | 22.04 | 15.88 | -27.9% |
