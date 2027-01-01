## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6456` (`v3`: 825 · `v4`: 1516 · `v5`: 4115)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,562,118.92` vs AEMO Baseline `A$2,103,654.06` (**+458,464.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,513,999.10` vs AEMO Baseline `A$2,058,975.73` (**+455,023.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,924.62` vs AEMO Baseline `A$72,733.15` (**-8,808.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,159.87` (`732.5 MWh`) vs AEMO Baseline `A$2,150,232.88` (`753.0 MWh`) (**+444,927.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.67 | 9.03 | -22.6% |
| QLD1 | 10.69 | 7.97 | -25.4% |
| SA1 | 26.35 | 21.32 | -19.1% |
| TAS1 | 19.15 | 13.39 | -30.1% |
| VIC1 | 22.30 | 15.90 | -28.7% |
