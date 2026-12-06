# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T01:50:00+11:00`
- **Published (Sydney):** `2026-12-07T01:42:11.661158+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `c1cffa2d732c423433bbac6764238eadf001d2ca37156e62b5d2182fb2c92dca`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.01 | **105.38** | 96.3 / 106.1 / 112.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **105.39** | 99.1 / 105.8 / 110.5 | +0.0 MW | +0.0 MW |
| **SA1** | 56.43 | **47.42** | 33.4 / 48.1 / 59.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **1.62** | -7.7 / -1.3 / 18.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-2.86** | -6.6 / -3.3 / 2.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 01:34 AEDT`
- **Settled pre-outcome intervals:** `46`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,259.49` vs AEMO Baseline `A$47,271.27` (**+5,988.22**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,779.44` vs AEMO Baseline `A$46,837.80` (**+5,941.64**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.78 | 4.88 | -50.1% |
| QLD1 | 5.79 | 4.21 | -27.3% |
| SA1 | 74.99 | 15.40 | -79.5% |
| TAS1 | 25.88 | 8.05 | -68.9% |
| VIC1 | 29.20 | 8.82 | -69.8% |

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
