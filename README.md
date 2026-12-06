# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T08:25:00+11:00`
- **Published (Sydney):** `2026-12-07T08:17:10.707136+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `49f551967f32842c041615bec755e1a94ca73a1818aea3bdedc8c6f760826d08`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.78 | **80.67** | 59.5 / 80.6 / 102.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.10 | **64.24** | 47.5 / 66.3 / 74.0 | +0.0 MW | +0.0 MW |
| **SA1** | 88.95 | **28.15** | -5.7 / 19.9 / 82.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-6.59** | -8.0 / -6.9 / -3.9 | -100.0 MW | +0.0 MW |
| **VIC1** | -7.01 | **-6.88** | -9.9 / -6.6 / -5.0 | +0.0 MW | +0.0 MW |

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
