# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T22:20:00+11:00`
- **Published (Sydney):** `2026-12-06T22:12:10.833952+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `a2f089c225d499e3520ced6d3c060fd9318fe03b9a3a53882d8070ea5677b966`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.10 | **141.16** | 127.4 / 141.3 / 155.0 | +100.0 MW | +100.0 MW |
| **QLD1** | 128.81 | **129.69** | 119.0 / 130.0 / 139.7 | +100.0 MW | +6.3 MW |
| **SA1** | 138.04 | **129.05** | 96.6 / 130.3 / 158.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 226.95 | **140.71** | 82.7 / 141.0 / 198.4 | +100.0 MW | +100.0 MW |
| **VIC1** | 246.41 | **154.72** | 100.8 / 153.7 / 211.5 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-06 22:06 AEDT`
- **Settled pre-outcome intervals:** `4`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$19,205.16` vs AEMO Baseline `A$12,729.36` (**+6,475.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$19,038.49` vs AEMO Baseline `A$12,621.02` (**+6,417.47**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 7.36 | 5.09 | -30.9% |
| QLD1 | 11.13 | 6.25 | -43.9% |
| SA1 | 10.61 | 11.33 | +6.8% |
| TAS1 | 70.67 | 31.26 | -55.8% |
| VIC1 | 75.62 | 36.85 | -51.3% |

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
