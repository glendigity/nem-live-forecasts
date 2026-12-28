## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5422` (`v3`: 825 · `v4`: 1516 · `v5`: 3081)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,188,795.88` vs AEMO Baseline `A$1,813,353.88` (**+375,442.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,148,984.55` vs AEMO Baseline `A$1,775,993.78` (**+372,990.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,103.69` vs AEMO Baseline `A$59,412.57` (**-7,308.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,161,890.81` (`38.4 MWh`) vs AEMO Baseline `A$1,799,824.07` (`77.3 MWh`) (**+362,066.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.30 | 9.34 | -24.1% |
| QLD1 | 10.50 | 7.93 | -24.5% |
| SA1 | 27.95 | 22.53 | -19.4% |
| TAS1 | 18.59 | 12.96 | -30.3% |
| VIC1 | 22.17 | 15.98 | -27.9% |
