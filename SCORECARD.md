## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2381` (`v3`: 825 · `v4`: 1516 · `v5`: 40)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,169,403.93` vs AEMO Baseline `A$938,254.54` (**+231,149.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,151,859.30` vs AEMO Baseline `A$920,334.30` (**+231,525.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,421.18` vs AEMO Baseline `A$34,210.62` (**-4,789.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,157,127.62` (`271.0 MWh`) vs AEMO Baseline `A$948,984.51` (`459.0 MWh`) (**+208,143.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.71 | 11.44 | -31.5% |
| QLD1 | 14.65 | 10.72 | -26.9% |
| SA1 | 44.19 | 37.19 | -15.9% |
| TAS1 | 15.76 | 12.14 | -23.0% |
| VIC1 | 15.99 | 12.84 | -19.7% |
