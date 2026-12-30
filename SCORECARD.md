## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5966` (`v3`: 825 · `v4`: 1516 · `v5`: 3625)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,390,478.81` vs AEMO Baseline `A$1,968,864.08` (**+421,614.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,346,074.44` vs AEMO Baseline `A$1,927,509.65` (**+418,564.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,116.13` vs AEMO Baseline `A$68,906.28` (**-8,790.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,818.89` (`419.0 MWh`) vs AEMO Baseline `A$2,005,377.26` (`583.9 MWh`) (**+393,441.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.28 | -23.2% |
| QLD1 | 11.02 | 8.18 | -25.7% |
| SA1 | 26.88 | 21.73 | -19.1% |
| TAS1 | 19.86 | 13.62 | -31.4% |
| VIC1 | 23.22 | 16.68 | -28.2% |
