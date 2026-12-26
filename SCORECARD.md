## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4959` (`v3`: 825 · `v4`: 1516 · `v5`: 2618)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,019,714.30` vs AEMO Baseline `A$1,676,071.99` (**+343,642.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,983,809.26` vs AEMO Baseline `A$1,641,810.81` (**+341,998.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,512.25` vs AEMO Baseline `A$55,938.16` (**-6,425.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,033,262.35` (`135.6 MWh`) vs AEMO Baseline `A$1,697,700.54` (`154.1 MWh`) (**+335,561.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.61 | 9.46 | -24.9% |
| QLD1 | 10.68 | 7.98 | -25.3% |
| SA1 | 28.51 | 23.65 | -17.1% |
| TAS1 | 19.30 | 13.28 | -31.2% |
| VIC1 | 23.06 | 16.58 | -28.1% |
