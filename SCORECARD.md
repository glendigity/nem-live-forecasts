## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4691` (`v3`: 825 · `v4`: 1516 · `v5`: 2350)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,932,169.52` vs AEMO Baseline `A$1,610,902.81` (**+321,266.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,898,309.28` vs AEMO Baseline `A$1,578,218.99` (**+320,090.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,305.68` vs AEMO Baseline `A$54,434.44` (**-6,128.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,946,597.22` (`450.2 MWh`) vs AEMO Baseline `A$1,632,638.63` (`431.9 MWh`) (**+313,958.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.91 | 9.65 | -25.3% |
| QLD1 | 10.94 | 8.16 | -25.4% |
| SA1 | 29.68 | 24.63 | -17.0% |
| TAS1 | 19.28 | 13.55 | -29.7% |
| VIC1 | 23.95 | 17.18 | -28.3% |
