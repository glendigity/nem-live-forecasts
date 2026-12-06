# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T03:20:00+11:00`
- **Published (Sydney):** `2026-12-07T03:12:11.499036+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `1d8d9c87a2a605f4d9f7950a883c811152eb5da36a3df927fb997e4fdbfebcd4`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **102.43** | 95.3 / 103.0 / 107.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 99.84 | **102.35** | 95.3 / 102.7 / 108.5 | +0.0 MW | +0.0 MW |
| **SA1** | 51.13 | **39.99** | 19.5 / 41.8 / 55.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-5.61** | -7.9 / -6.2 / -0.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-5.89** | -8.6 / -5.8 / -3.3 | +0.0 MW | +0.0 MW |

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
