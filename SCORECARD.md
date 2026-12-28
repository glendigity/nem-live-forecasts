## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5503` (`v3`: 825 · `v4`: 1516 · `v5`: 3162)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,191,464.75` vs AEMO Baseline `A$1,817,141.70` (**+374,323.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,151,186.05` vs AEMO Baseline `A$1,779,424.64` (**+371,761.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,522.58` vs AEMO Baseline `A$59,904.33` (**-7,381.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,190,774.90` (`357.3 MWh`) vs AEMO Baseline `A$1,825,676.69` (`228.7 MWh`) (**+365,098.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.22 | 9.28 | -24.1% |
| QLD1 | 10.43 | 7.89 | -24.4% |
| SA1 | 28.02 | 22.64 | -19.2% |
| TAS1 | 18.84 | 13.03 | -30.8% |
| VIC1 | 22.00 | 15.84 | -28.0% |
