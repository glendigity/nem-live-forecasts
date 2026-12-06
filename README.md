# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T03:40:00+11:00`
- **Published (Sydney):** `2026-12-07T03:32:09.241456+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `79d2963c757c21a3630ff5accb770428366e13976e18531aef7576f747b8a3f7`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 98.35 | **92.19** | 84.0 / 92.7 / 98.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **93.73** | 88.4 / 94.0 / 98.3 | +0.0 MW | +0.0 MW |
| **SA1** | 48.84 | **36.93** | 18.1 / 37.9 / 53.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-6.45** | -8.1 / -6.8 / -3.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-7.42** | -9.5 / -7.5 / -5.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 03:04 AEDT`
- **Settled pre-outcome intervals:** `63`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,412.01` vs AEMO Baseline `A$47,636.78` (**+5,775.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,910.88` vs AEMO Baseline `A$47,153.30` (**+5,757.58**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.55 | 4.33 | -49.4% |
| QLD1 | 5.53 | 3.93 | -28.9% |
| SA1 | 62.48 | 13.84 | -77.9% |
| TAS1 | 20.10 | 6.55 | -67.4% |
| VIC1 | 21.76 | 6.79 | -68.8% |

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
