## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2363` (`v3`: 825 · `v4`: 1516 · `v5`: 22)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,168,024.68` vs AEMO Baseline `A$932,686.42` (**+235,338.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,150,530.05` vs AEMO Baseline `A$914,849.51` (**+235,680.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,252.26` vs AEMO Baseline `A$34,045.86` (**-4,793.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,155,135.61` (`275.0 MWh`) vs AEMO Baseline `A$946,302.70` (`499.2 MWh`) (**+208,832.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.43 | -31.5% |
| QLD1 | 14.67 | 10.71 | -27.0% |
| SA1 | 44.41 | 37.40 | -15.8% |
| TAS1 | 15.77 | 12.16 | -22.9% |
| VIC1 | 16.02 | 12.86 | -19.7% |
