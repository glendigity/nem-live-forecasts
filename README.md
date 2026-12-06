# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T22:55:00+11:00`
- **Published (Sydney):** `2026-12-06T22:47:05.785804+11:00` (**`+175s`** before interval start)
- **SHA-256 Digest:** `269509c8dc9528cc0efe7f5b31b940ca1dfe28b61af699fa19313fc808be57b6`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 135.34 | **127.37** | 116.9 / 127.4 / 138.2 | +0.0 MW | -0.0 MW |
| **QLD1** | 115.15 | **116.83** | 108.2 / 116.9 / 125.6 | +0.0 MW | +0.0 MW |
| **SA1** | 133.89 | **99.97** | 70.1 / 99.3 / 132.2 | +0.0 MW | +100.0 MW |
| **TAS1** | 123.87 | **88.02** | 50.1 / 91.5 / 118.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 134.49 | **91.02** | 49.8 / 94.3 / 124.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-06 22:34 AEDT`
- **Settled pre-outcome intervals:** `10`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$44,397.37` vs AEMO Baseline `A$30,473.47` (**+13,923.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$44,022.37` vs AEMO Baseline `A$30,220.82` (**+13,801.55**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.20 | 6.09 | -25.7% |
| QLD1 | 9.35 | 5.93 | -36.5% |
| SA1 | 26.67 | 12.36 | -53.7% |
| TAS1 | 76.77 | 16.30 | -78.8% |
| VIC1 | 94.04 | 20.65 | -78.0% |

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
