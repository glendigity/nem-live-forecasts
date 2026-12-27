## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5130` (`v3`: 825 · `v4`: 1516 · `v5`: 2789)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,076,996.66` vs AEMO Baseline `A$1,714,113.76` (**+362,882.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,039,396.18` vs AEMO Baseline `A$1,678,433.91` (**+360,962.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,696.09` vs AEMO Baseline `A$57,229.03` (**-6,532.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,932.25` (`461.3 MWh`) vs AEMO Baseline `A$1,745,492.70` (`575.8 MWh`) (**+342,439.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.43 | -24.7% |
| QLD1 | 10.62 | 7.97 | -25.0% |
| SA1 | 27.87 | 23.13 | -17.0% |
| TAS1 | 18.98 | 13.18 | -30.6% |
| VIC1 | 22.57 | 16.29 | -27.9% |
