## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6550` (`v3`: 825 · `v4`: 1516 · `v5`: 4209)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,599,642.91` vs AEMO Baseline `A$2,127,441.01` (**+472,201.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,550,715.41` vs AEMO Baseline `A$2,082,204.35` (**+468,511.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,965.68` vs AEMO Baseline `A$74,450.10` (**-9,484.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,615,681.09` (`343.3 MWh`) vs AEMO Baseline `A$2,156,654.45` (`348.1 MWh`) (**+459,026.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.61 | 8.97 | -22.8% |
| QLD1 | 10.61 | 7.91 | -25.5% |
| SA1 | 26.09 | 21.11 | -19.1% |
| TAS1 | 18.99 | 13.28 | -30.1% |
| VIC1 | 22.10 | 15.75 | -28.8% |
