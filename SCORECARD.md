## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6093` (`v3`: 825 · `v4`: 1516 · `v5`: 3752)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,423,093.68` vs AEMO Baseline `A$2,027,007.36` (**+396,086.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,377,595.80` vs AEMO Baseline `A$1,984,334.99` (**+393,260.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,251.30` vs AEMO Baseline `A$70,068.61` (**-8,817.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,453,688.12` (`655.8 MWh`) vs AEMO Baseline `A$2,058,753.26` (`642.7 MWh`) (**+394,934.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.22 | -23.0% |
| QLD1 | 10.98 | 8.15 | -25.7% |
| SA1 | 26.68 | 21.64 | -18.9% |
| TAS1 | 19.74 | 13.67 | -30.8% |
| VIC1 | 22.95 | 16.49 | -28.2% |
