# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T13:30:00+11:00`
- **Published (Sydney):** `2026-12-07T13:22:07.874357+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `01a99f8abe206e7afeb482f1ff69a6a133642b455905f393f19e1d95a4b62183`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1330.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.15 | **115.14** | 76.0 / 114.9 / 154.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.12 | **82.72** | 64.6 / 84.4 / 95.0 | +0.0 MW | +0.0 MW |
| **SA1** | -134.50 | **-156.58** | -215.8 / -146.7 / -132.0 | +100.0 MW | +100.0 MW |
| **TAS1** | -7.31 | **-7.76** | -25.2 / -8.5 / 10.8 | -0.0 MW | +0.0 MW |
| **VIC1** | -45.00 | **-42.94** | -55.2 / -41.8 / -35.2 | +85.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 13:04 AEDT`
- **Settled pre-outcome intervals:** `123`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,694.19` vs AEMO Baseline `A$53,193.57` (**+500.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,784.56` vs AEMO Baseline `A$52,098.81` (**+685.76**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$46,741.98` (`503.9 MWh`) vs AEMO Baseline `A$42,665.73` (`477.3 MWh`) (**+4,076.25**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.56 | 6.32 | -40.1% |
| QLD1 | 7.99 | 6.22 | -22.2% |
| SA1 | 52.43 | 14.11 | -73.1% |
| TAS1 | 12.49 | 5.89 | -52.8% |
| VIC1 | 12.64 | 4.70 | -62.8% |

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
