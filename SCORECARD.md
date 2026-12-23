## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3890` (`v3`: 825 · `v4`: 1516 · `v5`: 1549)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,475.30` vs AEMO Baseline `A$1,539,267.21` (**+282,208.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,791,849.79` vs AEMO Baseline `A$1,510,070.34` (**+281,779.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,433.26` vs AEMO Baseline `A$50,508.58` (**-6,075.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,843,227.38` (`561.3 MWh`) vs AEMO Baseline `A$1,554,957.70` (`242.0 MWh`) (**+288,269.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.72 | 9.99 | -27.2% |
| QLD1 | 11.79 | 8.76 | -25.7% |
| SA1 | 34.39 | 28.35 | -17.6% |
| TAS1 | 17.80 | 13.92 | -21.8% |
| VIC1 | 26.80 | 19.11 | -28.7% |
