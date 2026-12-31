## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6299` (`v3`: 825 · `v4`: 1516 · `v5`: 3958)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,512,997.55` vs AEMO Baseline `A$2,082,041.53` (**+430,956.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,465,885.83` vs AEMO Baseline `A$2,038,081.34` (**+427,804.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,944.25` vs AEMO Baseline `A$71,821.33` (**-8,877.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,528,830.09` (`354.8 MWh`) vs AEMO Baseline `A$2,109,902.67` (`408.6 MWh`) (**+418,927.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.7% |
| QLD1 | 10.86 | 8.08 | -25.6% |
| SA1 | 26.35 | 21.38 | -18.9% |
| TAS1 | 19.37 | 13.50 | -30.3% |
| VIC1 | 22.47 | 16.14 | -28.2% |
