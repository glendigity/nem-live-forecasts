## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2937` (`v3`: 825 · `v4`: 1516 · `v5`: 596)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,292,692.54` vs AEMO Baseline `A$1,052,406.27` (**+240,286.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,271,498.90` vs AEMO Baseline `A$1,031,041.21` (**+240,457.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,039.51` vs AEMO Baseline `A$38,047.33` (**-5,007.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,291,022.06` (`323.4 MWh`) vs AEMO Baseline `A$1,077,238.88` (`612.4 MWh`) (**+213,783.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.65 | 11.07 | -29.3% |
| QLD1 | 13.53 | 10.00 | -26.1% |
| SA1 | 37.65 | 31.74 | -15.7% |
| TAS1 | 14.78 | 11.76 | -20.4% |
| VIC1 | 15.20 | 12.42 | -18.3% |
