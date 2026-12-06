# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T07:30:00+11:00`
- **Published (Sydney):** `2026-12-07T07:22:08.250283+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `7058b4160338beadf40d03f347ed408ed7c7947a5fbde4db0a8480ebacf74621`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 96.20 | **81.86** | 57.5 / 83.7 / 101.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 83.42 | **71.85** | 45.4 / 75.9 / 87.9 | +0.0 MW | +0.0 MW |
| **SA1** | 101.59 | **62.56** | 31.8 / 59.5 / 101.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.08 | **2.09** | -1.5 / 0.2 / 14.1 | -100.0 MW | -100.0 MW |
| **VIC1** | 0.08 | **-0.03** | -4.0 / -0.0 / 4.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 07:04 AEDT`
- **Settled pre-outcome intervals:** `102`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$56,112.88` vs AEMO Baseline `A$53,743.50` (**+2,369.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$55,452.05` vs AEMO Baseline `A$52,843.87` (**+2,608.18**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$38,812.78` (`118.0 MWh`) vs AEMO Baseline `A$35,125.71` (`98.5 MWh`) (**+3,687.07**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.59 | 5.49 | -48.1% |
| QLD1 | 7.79 | 5.31 | -31.9% |
| SA1 | 55.09 | 13.75 | -75.0% |
| TAS1 | 12.90 | 5.06 | -60.8% |
| VIC1 | 14.37 | 5.03 | -65.0% |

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
