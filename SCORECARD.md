## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2825` (`v3`: 825 · `v4`: 1516 · `v5`: 484)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,263,013.07` vs AEMO Baseline `A$1,039,001.23` (**+224,011.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,242,727.34` vs AEMO Baseline `A$1,018,399.18` (**+224,328.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,509.50` vs AEMO Baseline `A$37,418.24` (**-4,908.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,270,547.04` (`421.9 MWh`) vs AEMO Baseline `A$1,051,898.43` (`444.0 MWh`) (**+218,648.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.92 | 11.20 | -29.6% |
| QLD1 | 13.83 | 10.14 | -26.6% |
| SA1 | 38.91 | 32.82 | -15.6% |
| TAS1 | 14.98 | 11.92 | -20.4% |
| VIC1 | 15.33 | 12.57 | -18.0% |
