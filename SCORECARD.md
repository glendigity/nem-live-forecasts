## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4791` (`v3`: 825 · `v4`: 1516 · `v5`: 2450)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,939,671.13` vs AEMO Baseline `A$1,618,823.88` (**+320,847.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,904,880.28` vs AEMO Baseline `A$1,585,325.84` (**+319,554.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,044.43` vs AEMO Baseline `A$55,223.78` (**-6,179.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,992,535.90` (`959.5 MWh`) vs AEMO Baseline `A$1,670,453.30` (`848.1 MWh`) (**+322,082.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.82 | 9.60 | -25.1% |
| QLD1 | 10.84 | 8.11 | -25.2% |
| SA1 | 29.19 | 24.23 | -17.0% |
| TAS1 | 19.77 | 13.56 | -31.4% |
| VIC1 | 23.62 | 16.96 | -28.2% |
