## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6254` (`v3`: 825 · `v4`: 1516 · `v5`: 3913)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,475,786.30` vs AEMO Baseline `A$2,043,489.53` (**+432,296.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,429,466.06` vs AEMO Baseline `A$2,000,262.66` (**+429,203.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,611.71` vs AEMO Baseline `A$71,555.01` (**-8,943.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,503,058.52` (`628.1 MWh`) vs AEMO Baseline `A$2,101,549.35` (`852.9 MWh`) (**+401,509.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.7% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.42 | 21.47 | -18.7% |
| TAS1 | 19.42 | 13.50 | -30.5% |
| VIC1 | 22.56 | 16.21 | -28.1% |
