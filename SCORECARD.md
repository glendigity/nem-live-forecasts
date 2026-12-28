## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5275` (`v3`: 825 · `v4`: 1516 · `v5`: 2934)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,120,971.61` vs AEMO Baseline `A$1,745,857.67` (**+375,113.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,082,442.12` vs AEMO Baseline `A$1,709,527.83` (**+372,914.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,364.53` vs AEMO Baseline `A$58,494.73` (**-7,130.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,122,594.45` (`390.1 MWh`) vs AEMO Baseline `A$1,762,699.59` (`472.8 MWh`) (**+359,894.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.40 | 9.38 | -24.4% |
| QLD1 | 10.51 | 7.89 | -24.9% |
| SA1 | 27.55 | 22.70 | -17.6% |
| TAS1 | 18.76 | 13.06 | -30.4% |
| VIC1 | 22.30 | 16.04 | -28.1% |
