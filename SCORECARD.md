## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5821` (`v3`: 825 · `v4`: 1516 · `v5`: 3480)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,325,840.29` vs AEMO Baseline `A$1,940,651.86` (**+385,188.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,282,742.23` vs AEMO Baseline `A$1,900,345.07` (**+382,397.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,017.01` vs AEMO Baseline `A$66,606.90` (**-8,589.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,340,205.92` (`389.4 MWh`) vs AEMO Baseline `A$1,958,909.71` (`294.5 MWh`) (**+381,296.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.25 | -23.1% |
| QLD1 | 10.73 | 8.04 | -25.0% |
| SA1 | 27.32 | 22.09 | -19.1% |
| TAS1 | 20.02 | 13.68 | -31.7% |
| VIC1 | 23.56 | 16.93 | -28.2% |
