# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T05:40:00+11:00`
- **Published (Sydney):** `2026-12-07T05:32:10.262655+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `7bd04b080788cca2306711757a2af9307bc9df5e6eafcfaf51afc0915baeff9e`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **115.41** | 104.8 / 115.9 / 124.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 113.32 | **119.79** | 109.7 / 119.7 / 130.7 | +0.0 MW | +0.0 MW |
| **SA1** | 1.34 | **8.59** | -11.2 / 1.1 / 49.7 | -100.0 MW | -100.0 MW |
| **TAS1** | -0.59 | **-1.34** | -3.8 / -1.5 / 1.9 | -100.0 MW | -100.0 MW |
| **VIC1** | -0.56 | **-1.44** | -5.7 / -1.5 / 3.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 05:34 AEDT`
- **Settled pre-outcome intervals:** `84`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,665.93` vs AEMO Baseline `A$43,312.84` (**+10,353.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$53,123.13` vs AEMO Baseline `A$42,682.62` (**+10,440.51**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 7.83 | 4.38 | -44.1% |
| QLD1 | 5.38 | 4.16 | -22.7% |
| SA1 | 57.97 | 14.22 | -75.5% |
| TAS1 | 15.41 | 5.63 | -63.5% |
| VIC1 | 16.77 | 5.54 | -67.0% |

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
