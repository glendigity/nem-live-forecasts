# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T05:10:00+11:00`
- **Published (Sydney):** `2026-12-07T05:02:10.945832+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `ad39f7f19981021f2db8a3d85bf664346035d56ce771c939c4fe01071f9e2dbe`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **112.21** | 100.5 / 113.1 / 121.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.05 | **114.37** | 105.9 / 115.0 / 121.1 | +0.0 MW | +0.0 MW |
| **SA1** | 23.50 | **11.23** | -13.6 / 6.0 / 49.6 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **5.48** | -9.0 / -3.6 / 45.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-4.35** | -7.8 / -4.5 / -0.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 05:04 AEDT`
- **Settled pre-outcome intervals:** `79`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,638.95` vs AEMO Baseline `A$41,368.27` (**+12,270.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$53,104.48` vs AEMO Baseline `A$40,792.64` (**+12,311.84**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 7.92 | 4.33 | -45.4% |
| QLD1 | 5.28 | 4.05 | -23.3% |
| SA1 | 57.37 | 13.85 | -75.9% |
| TAS1 | 16.32 | 5.65 | -65.4% |
| VIC1 | 17.66 | 5.73 | -67.5% |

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
