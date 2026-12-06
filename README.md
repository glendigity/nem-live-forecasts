# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T23:55:00+11:00`
- **Published (Sydney):** `2026-12-06T23:47:09.519143+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `65dd21de5c34fcaa24d1330cd905d2b663e9441c842b32aa403b5c33558b20c5`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **109.61** | 99.7 / 110.0 / 118.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.45 | **100.06** | 92.5 / 100.3 / 107.2 | +0.0 MW | +0.0 MW |
| **SA1** | 110.12 | **63.49** | 44.3 / 60.3 / 91.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.19 | **1.41** | -6.1 / -0.7 / 15.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-0.47** | -6.8 / -1.3 / 8.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-06 23:34 AEDT`
- **Settled pre-outcome intervals:** `22`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,275.93` vs AEMO Baseline `A$44,761.14` (**+8,514.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,815.49` vs AEMO Baseline `A$44,366.83` (**+8,448.66**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.03 | 5.40 | -40.2% |
| QLD1 | 7.59 | 4.72 | -37.8% |
| SA1 | 104.13 | 21.98 | -78.9% |
| TAS1 | 49.02 | 13.83 | -71.8% |
| VIC1 | 57.94 | 17.46 | -69.9% |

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
