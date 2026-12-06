# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T08:35:00+11:00`
- **Published (Sydney):** `2026-12-07T08:27:09.474653+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `64d957275106bd0277bbe3a0362425594e0a7fa56189ff1da89f9f2c86f1f363`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.21 | **82.42** | 53.6 / 80.7 / 116.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 42.31 | **39.65** | 28.7 / 40.5 / 47.9 | +0.0 MW | -3.2 MW |
| **SA1** | 31.34 | **7.06** | -15.9 / 2.5 / 41.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-6.49** | -8.2 / -7.0 / -2.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-8.33** | -13.0 / -8.0 / -5.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 08:04 AEDT`
- **Settled pre-outcome intervals:** `114`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$51,121.94` vs AEMO Baseline `A$53,654.53` (**-2,532.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$50,315.52` vs AEMO Baseline `A$52,676.70` (**-2,361.18**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$38,140.33` (`220.1 MWh`) vs AEMO Baseline `A$35,650.19` (`169.3 MWh`) (**+2,490.14**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.53 | 6.25 | -40.7% |
| QLD1 | 7.87 | 6.13 | -22.1% |
| SA1 | 53.38 | 13.62 | -74.5% |
| TAS1 | 11.84 | 5.05 | -57.4% |
| VIC1 | 13.21 | 4.81 | -63.6% |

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
