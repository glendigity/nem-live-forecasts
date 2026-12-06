# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T06:40:00+11:00`
- **Published (Sydney):** `2026-12-07T06:32:05.664130+11:00` (**`+175s`** before interval start)
- **SHA-256 Digest:** `fe532a35c1e69c33fe0b24ad78c365907b4640676b249b6a24cab5b56f52bf4c`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.55 | **104.82** | 78.7 / 108.9 / 120.1 | +0.0 MW | +85.0 MW |
| **QLD1** | 114.73 | **104.71** | 83.1 / 108.3 / 116.4 | +0.0 MW | +100.0 MW |
| **SA1** | 86.37 | **58.82** | 29.0 / 60.5 / 84.6 | +0.0 MW | +85.0 MW |
| **TAS1** | 1.16 | **1.77** | 0.2 / 1.5 / 4.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 12.05 | **5.22** | -2.5 / 5.5 / 12.2 | +85.0 MW | +100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 06:34 AEDT`
- **Settled pre-outcome intervals:** `96`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$56,183.16` vs AEMO Baseline `A$51,156.91` (**+5,026.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$55,529.41` vs AEMO Baseline `A$50,322.28` (**+5,207.13**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.85 | 5.20 | -47.2% |
| QLD1 | 7.38 | 5.13 | -30.4% |
| SA1 | 56.49 | 14.31 | -74.7% |
| TAS1 | 13.65 | 5.26 | -61.4% |
| VIC1 | 14.84 | 5.14 | -65.4% |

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
