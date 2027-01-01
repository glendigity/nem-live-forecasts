## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6556` (`v3`: 825 · `v4`: 1516 · `v5`: 4215)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,601,826.91` vs AEMO Baseline `A$2,130,331.93` (**+471,494.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,552,832.75` vs AEMO Baseline `A$2,085,045.26` (**+467,787.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,995.23` vs AEMO Baseline `A$74,479.95` (**-9,484.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,617,827.97` (`404.8 MWh`) vs AEMO Baseline `A$2,159,525.21` (`377.4 MWh`) (**+458,302.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 8.96 | -22.8% |
| QLD1 | 10.60 | 7.90 | -25.5% |
| SA1 | 26.08 | 21.10 | -19.1% |
| TAS1 | 18.98 | 13.27 | -30.1% |
| VIC1 | 22.09 | 15.73 | -28.8% |
