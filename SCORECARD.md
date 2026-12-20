## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3148` (`v3`: 825 · `v4`: 1516 · `v5`: 807)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,328,123.65` vs AEMO Baseline `A$1,086,614.35` (**+241,509.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,305,334.95` vs AEMO Baseline `A$1,063,696.80` (**+241,638.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,836.22` vs AEMO Baseline `A$41,206.18` (**-5,369.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,581.23` (`772.6 MWh`) vs AEMO Baseline `A$1,131,742.72` (`756.2 MWh`) (**+235,838.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.11 | 10.81 | -28.4% |
| QLD1 | 13.04 | 9.69 | -25.7% |
| SA1 | 35.78 | 30.10 | -15.9% |
| TAS1 | 15.28 | 11.88 | -22.2% |
| VIC1 | 16.30 | 12.52 | -23.2% |
