## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6521` (`v3`: 825 · `v4`: 1516 · `v5`: 4180)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,584,215.80` vs AEMO Baseline `A$2,116,403.04` (**+467,812.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,535,779.32` vs AEMO Baseline `A$2,071,541.38` (**+464,237.94**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,867.29` vs AEMO Baseline `A$73,855.24` (**-8,987.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,594,411.52` (`389.0 MWh`) vs AEMO Baseline `A$2,152,182.75` (`554.1 MWh`) (**+442,228.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 8.97 | -22.7% |
| QLD1 | 10.62 | 7.92 | -25.4% |
| SA1 | 26.14 | 21.15 | -19.1% |
| TAS1 | 19.04 | 13.31 | -30.1% |
| VIC1 | 22.16 | 15.80 | -28.7% |
