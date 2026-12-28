## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5293` (`v3`: 825 · `v4`: 1516 · `v5`: 2952)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,107,814.47` vs AEMO Baseline `A$1,744,505.89` (**+363,308.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,069,034.99` vs AEMO Baseline `A$1,708,049.58` (**+360,985.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,600.11` vs AEMO Baseline `A$58,730.59` (**-7,130.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,122,858.73` (`620.5 MWh`) vs AEMO Baseline `A$1,763,416.68` (`572.7 MWh`) (**+359,442.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.38 | 9.37 | -24.3% |
| QLD1 | 10.49 | 7.88 | -24.9% |
| SA1 | 27.90 | 22.69 | -18.7% |
| TAS1 | 18.74 | 13.03 | -30.5% |
| VIC1 | 22.27 | 16.00 | -28.1% |
