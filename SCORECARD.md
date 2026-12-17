## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2451` (`v3`: 825 · `v4`: 1516 · `v5`: 110)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,997.90` vs AEMO Baseline `A$952,216.26` (**+226,781.64**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,989.94` vs AEMO Baseline `A$933,921.02` (**+227,068.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,885.96` vs AEMO Baseline `A$34,743.29` (**-4,857.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,175,090.27` (`102.8 MWh`) vs AEMO Baseline `A$957,819.95` (`236.2 MWh`) (**+217,270.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.55 | 11.32 | -31.6% |
| QLD1 | 14.44 | 10.60 | -26.6% |
| SA1 | 43.23 | 36.36 | -15.9% |
| TAS1 | 15.69 | 12.10 | -22.9% |
| VIC1 | 15.90 | 12.79 | -19.6% |
