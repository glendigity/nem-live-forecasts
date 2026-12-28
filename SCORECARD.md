## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5410` (`v3`: 825 · `v4`: 1516 · `v5`: 3069)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,189,141.24` vs AEMO Baseline `A$1,812,922.95` (**+376,218.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,149,424.72` vs AEMO Baseline `A$1,775,616.63` (**+373,808.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,075.06` vs AEMO Baseline `A$59,355.24` (**-7,280.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,155,507.95` (`24.2 MWh`) vs AEMO Baseline `A$1,795,370.88` (`85.5 MWh`) (**+360,137.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.31 | 9.34 | -24.2% |
| QLD1 | 10.51 | 7.93 | -24.5% |
| SA1 | 28.01 | 22.55 | -19.5% |
| TAS1 | 18.59 | 12.94 | -30.4% |
| VIC1 | 22.08 | 15.90 | -28.0% |
