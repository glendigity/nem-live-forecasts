# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T08:00:00+11:00`
- **Published (Sydney):** `2026-12-07T07:52:10.389328+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `f90df750384187397788a6831b9bbad033ef17a8570a37c2c3b0a20dcd3f5206`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0800.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **77.93** | 60.5 / 78.0 / 95.5 | -100.0 MW | +0.0 MW |
| **QLD1** | 68.17 | **63.78** | 46.9 / 65.9 / 74.0 | +0.0 MW | +0.0 MW |
| **SA1** | 91.86 | **56.41** | 22.5 / 52.8 / 98.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -0.59 | **4.28** | -3.7 / -0.9 / 33.0 | -100.0 MW | -100.0 MW |
| **VIC1** | -0.56 | **-2.59** | -9.2 / -2.2 / 2.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 07:34 AEDT`
- **Settled pre-outcome intervals:** `108`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,038.71` vs AEMO Baseline `A$53,742.86` (**-704.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,294.55` vs AEMO Baseline `A$52,815.03` (**-520.48**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$38,311.79` (`190.7 MWh`) vs AEMO Baseline `A$35,595.70` (`139.9 MWh`) (**+2,716.09**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.60 | 6.29 | -40.7% |
| QLD1 | 7.79 | 5.97 | -23.3% |
| SA1 | 53.77 | 13.59 | -74.7% |
| TAS1 | 12.26 | 4.92 | -59.8% |
| VIC1 | 13.71 | 4.82 | -64.9% |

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
