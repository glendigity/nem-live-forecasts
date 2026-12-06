# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T06:20:00+11:00`
- **Published (Sydney):** `2026-12-07T06:12:10.976815+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `b50f8ca6d056a2a1d70607cacc6da560a6180ba0d0781f8771382b9b71dd28e9`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0620.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 159.99 | **135.86** | 102.9 / 140.3 / 158.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 150.70 | **142.79** | 113.9 / 146.4 / 163.1 | +0.0 MW | +100.0 MW |
| **SA1** | 93.12 | **62.37** | 27.5 / 61.8 / 100.2 | +100.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **5.46** | -1.9 / 1.7 / 24.9 | +100.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **4.28** | -3.0 / 2.6 / 17.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 06:04 AEDT`
- **Settled pre-outcome intervals:** `90`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,837.74` vs AEMO Baseline `A$49,510.02` (**+4,327.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$53,244.41` vs AEMO Baseline `A$48,746.47` (**+4,497.94**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.62 | 4.33 | -49.8% |
| QLD1 | 5.96 | 4.21 | -29.3% |
| SA1 | 58.46 | 14.46 | -75.3% |
| TAS1 | 14.40 | 5.34 | -62.9% |
| VIC1 | 15.66 | 5.25 | -66.5% |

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
