## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6661` (`v3`: 825 · `v4`: 1516 · `v5`: 4320)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,632,973.83` vs AEMO Baseline `A$2,147,246.23` (**+485,727.60**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,583,249.50` vs AEMO Baseline `A$2,101,257.55` (**+481,991.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,769.48` vs AEMO Baseline `A$75,002.56` (**-9,233.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,671,927.84` (`910.7 MWh`) vs AEMO Baseline `A$2,197,415.33` (`869.1 MWh`) (**+474,512.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.52 | 8.92 | -22.5% |
| QLD1 | 10.52 | 7.85 | -25.4% |
| SA1 | 26.20 | 21.44 | -18.2% |
| TAS1 | 18.99 | 13.28 | -30.1% |
| VIC1 | 21.88 | 15.60 | -28.7% |
