## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6588` (`v3`: 825 · `v4`: 1516 · `v5`: 4247)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,618,322.37` vs AEMO Baseline `A$2,140,304.07` (**+478,018.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,569,127.94` vs AEMO Baseline `A$2,094,850.19` (**+474,277.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,187.64` vs AEMO Baseline `A$74,630.14` (**-9,442.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,634,315.58` (`589.4 MWh`) vs AEMO Baseline `A$2,169,480.34` (`476.4 MWh`) (**+464,835.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.56 | 8.94 | -22.7% |
| QLD1 | 10.55 | 7.87 | -25.5% |
| SA1 | 26.03 | 21.07 | -19.0% |
| TAS1 | 18.94 | 13.25 | -30.1% |
| VIC1 | 22.01 | 15.67 | -28.8% |
