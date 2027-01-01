## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6480` (`v3`: 825 · `v4`: 1516 · `v5`: 4139)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,566,809.58` vs AEMO Baseline `A$2,105,341.64` (**+461,467.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,518,623.09` vs AEMO Baseline `A$2,060,638.31` (**+457,984.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,988.47` vs AEMO Baseline `A$72,796.80` (**-8,808.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,727.52` (`660.1 MWh`) vs AEMO Baseline `A$2,151,248.45` (`725.9 MWh`) (**+444,479.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.65 | 9.01 | -22.7% |
| QLD1 | 10.67 | 7.96 | -25.4% |
| SA1 | 26.27 | 21.25 | -19.1% |
| TAS1 | 19.09 | 13.35 | -30.1% |
| VIC1 | 22.24 | 15.86 | -28.7% |
