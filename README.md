# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T21:55:00+11:00`
- **Published (Sydney):** `2026-12-30T21:47:11.472890+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `f5781001c79102c344ed8f84e80f601de283c86a64189c15557562abd29c8f39`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 121.64 | **120.17** | 111.4 / 119.8 / 130.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 162.81 | **167.77** | 146.1 / 166.6 / 193.1 | +0.0 MW | +0.0 MW |
| **SA1** | 109.44 | **109.51** | 98.7 / 109.3 / 120.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 103.63 | **100.75** | 91.2 / 101.1 / 109.0 | +100.0 MW | +0.0 MW |
| **VIC1** | 106.62 | **105.05** | 95.7 / 105.0 / 114.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5900` (`v3`: 825 · `v4`: 1516 · `v5`: 3559)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,346,912.42` vs AEMO Baseline `A$1,950,249.14` (**+396,663.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,302,885.13` vs AEMO Baseline `A$1,909,056.79` (**+393,828.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,860.28` vs AEMO Baseline `A$67,472.94` (**-8,612.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,389,880.64` (`794.6 MWh`) vs AEMO Baseline `A$1,996,817.91` (`726.3 MWh`) (**+393,062.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.13 | 9.33 | -23.1% |
| QLD1 | 10.97 | 8.14 | -25.8% |
| SA1 | 27.04 | 21.88 | -19.1% |
| TAS1 | 19.96 | 13.69 | -31.4% |
| VIC1 | 23.37 | 16.79 | -28.2% |

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.

## 30-Day Shadow-Mode Pilots

Interested in benchmarking **NEM PricePredict** against your incumbent autobidder on your own BESS or VPP asset specs? Email **glen.maisey@gmail.com**.
