## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6544` (`v3`: 825 · `v4`: 1516 · `v5`: 4203)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,597,340.35` vs AEMO Baseline `A$2,125,017.56` (**+472,322.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,548,513.83` vs AEMO Baseline `A$2,079,830.90` (**+468,682.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,942.35` vs AEMO Baseline `A$74,426.45` (**-9,484.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,613,456.18` (`250.2 MWh`) vs AEMO Baseline `A$2,154,257.35` (`302.0 MWh`) (**+459,198.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.62 | 8.97 | -22.8% |
| QLD1 | 10.62 | 7.91 | -25.5% |
| SA1 | 26.09 | 21.09 | -19.2% |
| TAS1 | 19.01 | 13.29 | -30.1% |
| VIC1 | 22.12 | 15.76 | -28.8% |
