# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T16:55:00+11:00`
- **Published (Sydney):** `2026-12-17T16:47:10.229213+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `275f85b03c09de46e1454658f0e993be353ab61e40f1c0e28f897d91a6dfd981`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.85 | **136.90** | 118.6 / 136.2 / 157.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 110.70 | **123.02** | 105.9 / 121.6 / 145.1 | +0.0 MW | -100.0 MW |
| **SA1** | -7.10 | **-7.57** | -15.7 / -6.7 / -2.7 | -100.0 MW | -100.0 MW |
| **TAS1** | 73.03 | **-0.27** | -23.1 / -1.5 / 29.7 | +0.0 MW | +100.0 MW |
| **VIC1** | -1.11 | **-2.08** | -8.4 / -1.5 / 2.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2276` (`v3`: 825 · `v4`: 1451)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,140,049.94` vs AEMO Baseline `A$931,457.37` (**+208,592.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,123,288.24` vs AEMO Baseline `A$914,387.12` (**+208,901.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,666.65` vs AEMO Baseline `A$33,440.41` (**-4,773.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,128,512.92` (`300.8 MWh`) vs AEMO Baseline `A$928,283.90` (`344.2 MWh`) (**+200,229.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.75 | 11.45 | -31.6% |
| QLD1 | 14.79 | 10.74 | -27.4% |
| SA1 | 45.70 | 38.54 | -15.7% |
| TAS1 | 15.74 | 12.37 | -21.4% |
| VIC1 | 16.11 | 12.96 | -19.6% |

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
