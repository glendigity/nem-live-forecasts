## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5171` (`v3`: 825 · `v4`: 1516 · `v5`: 2830)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,102,550.64` vs AEMO Baseline `A$1,723,194.10` (**+379,356.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,064,734.94` vs AEMO Baseline `A$1,687,447.59` (**+377,287.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,952.47` vs AEMO Baseline `A$57,981.61` (**-7,029.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,086,864.08` (`244.6 MWh`) vs AEMO Baseline `A$1,746,547.92` (`503.5 MWh`) (**+340,316.16**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.48 | 9.41 | -24.6% |
| QLD1 | 10.58 | 7.94 | -24.9% |
| SA1 | 27.79 | 23.03 | -17.1% |
| TAS1 | 18.93 | 13.14 | -30.6% |
| VIC1 | 22.51 | 16.22 | -27.9% |
