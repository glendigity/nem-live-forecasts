# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T10:15:00+11:00`
- **Published (Sydney):** `2026-12-07T10:12:09.451192+11:00` (**`+-129s`** before interval start)
- **SHA-256 Digest:** `536b277c6419d8fb3f9fb980cf423dc9439df33f815b157a07e0e290c32e3596`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.43 | **92.65** | 69.1 / 91.0 / 122.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.53 | **67.39** | 47.9 / 69.6 / 80.0 | +0.0 MW | +0.0 MW |
| **SA1** | -99.68 | **-98.21** | -109.0 / -99.7 / -82.2 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.04 | **-4.69** | -13.0 / -5.6 / 6.6 | -0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-18.91** | -30.9 / -17.4 / -12.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 10:04 AEDT`
- **Settled pre-outcome intervals:** `119`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$49,712.87` vs AEMO Baseline `A$52,702.40` (**-2,989.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$48,869.91` vs AEMO Baseline `A$51,699.30` (**-2,829.39**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$41,679.81` (`346.0 MWh`) vs AEMO Baseline `A$39,984.25` (`278.2 MWh`) (**+1,695.56**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.59 | 6.31 | -40.4% |
| QLD1 | 7.95 | 6.20 | -22.0% |
| SA1 | 54.00 | 14.36 | -73.4% |
| TAS1 | 12.04 | 5.38 | -55.3% |
| VIC1 | 12.73 | 4.68 | -63.2% |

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
