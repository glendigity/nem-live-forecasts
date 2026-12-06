# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T10:00:00+11:00`
- **Published (Sydney):** `2026-12-07T09:57:08.033807+11:00` (**`+-128s`** before interval start)
- **SHA-256 Digest:** `77c6498f2e3f86a04eafbb64021dc3387895ecc3b1fa35e3b1fe0ca28350ea06`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.40 | **92.90** | 71.7 / 91.2 / 120.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.90 | **74.18** | 61.5 / 74.9 / 84.4 | +0.0 MW | +0.0 MW |
| **SA1** | -83.05 | **-94.16** | -110.4 / -94.1 / -77.6 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **-13.75** | -25.6 / -13.3 / -2.9 | -100.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-31.67** | -41.4 / -32.2 / -20.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 09:34 AEDT`
- **Settled pre-outcome intervals:** `119`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$49,712.87` vs AEMO Baseline `A$52,702.40` (**-2,989.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$48,869.91` vs AEMO Baseline `A$51,699.30` (**-2,829.39**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$41,679.81` (`284.5 MWh`) vs AEMO Baseline `A$39,659.87` (`230.7 MWh`) (**+2,019.94**)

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
