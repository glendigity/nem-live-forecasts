# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T06:25:00+11:00`
- **Published (Sydney):** `2026-12-07T06:17:10.001495+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `39050e2d4c0b2f353261afb817244846bfe349f1084392b06d5704846a40f9aa`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 156.95 | **120.20** | 95.2 / 122.6 / 139.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 147.84 | **123.93** | 101.0 / 126.0 / 142.2 | +0.0 MW | +100.0 MW |
| **SA1** | 91.56 | **64.32** | 31.4 / 64.9 / 97.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.02 | **3.65** | -1.5 / 1.4 / 16.5 | +100.0 MW | +0.0 MW |
| **VIC1** | 0.02 | **4.78** | -3.4 / 3.0 / 19.3 | +0.0 MW | -100.0 MW |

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
