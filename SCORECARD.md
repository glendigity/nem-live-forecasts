## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6305` (`v3`: 825 · `v4`: 1516 · `v5`: 3964)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,517,540.00` vs AEMO Baseline `A$2,086,412.30` (**+431,127.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,470,361.62` vs AEMO Baseline `A$2,042,368.77` (**+427,992.85**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,961.14` vs AEMO Baseline `A$71,838.89` (**-8,877.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,533,322.76` (`399.6 MWh`) vs AEMO Baseline `A$2,114,207.67` (`468.7 MWh`) (**+419,115.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.84 | 9.15 | -22.7% |
| QLD1 | 10.85 | 8.08 | -25.6% |
| SA1 | 26.34 | 21.37 | -18.9% |
| TAS1 | 19.38 | 13.51 | -30.3% |
| VIC1 | 22.45 | 16.13 | -28.2% |
