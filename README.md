# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T05:35:00+11:00`
- **Published (Sydney):** `2026-12-07T05:27:05.132293+11:00` (**`+175s`** before interval start)
- **SHA-256 Digest:** `ad1c92dc27b6eb8e0395fc779bb32b15ee90921e18f4322bd8526845ff183d1a`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 136.08 | **118.66** | 101.6 / 119.8 / 133.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 129.83 | **123.89** | 109.4 / 124.9 / 135.8 | +0.0 MW | +100.0 MW |
| **SA1** | 74.30 | **16.75** | -14.2 / 6.8 / 72.7 | +0.0 MW | +100.0 MW |
| **TAS1** | -7.31 | **-5.15** | -9.0 / -6.1 / 2.2 | -100.0 MW | -100.0 MW |
| **VIC1** | -6.10 | **-4.82** | -8.8 / -5.1 / 0.3 | -100.0 MW | +0.0 MW |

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
