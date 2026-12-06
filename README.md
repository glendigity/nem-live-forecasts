# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T08:10:00+11:00`
- **Published (Sydney):** `2026-12-07T08:02:08.618861+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `92059eb9468aa6ac2b68882e780830249524d729f67dde7c29f40d0826b8d3c3`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 93.15 | **87.70** | 67.6 / 87.3 / 109.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 71.03 | **56.39** | 38.8 / 57.6 / 70.3 | +0.0 MW | +0.0 MW |
| **SA1** | 97.70 | **59.30** | 24.4 / 58.2 / 96.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.18 | **44.23** | 6.5 / 41.5 / 87.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 0.00 | **-1.12** | -6.0 / -0.8 / 2.4 | +0.0 MW | +0.0 MW |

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
