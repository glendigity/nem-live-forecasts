# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T04:30:00+11:00`
- **Published (Sydney):** `2026-12-07T04:27:07.763098+11:00` (**`+-127s`** before interval start)
- **SHA-256 Digest:** `f518378d72869805459187d8bb7bf2044e633b6cac18984954ffcfda63900c01`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0430.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.44 | **105.67** | 98.0 / 105.9 / 112.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 102.86 | **107.96** | 101.6 / 107.8 / 115.0 | +0.0 MW | +0.0 MW |
| **SA1** | 5.39 | **-2.30** | -9.1 / -2.7 / 5.9 | +0.0 MW | -100.0 MW |
| **TAS1** | -6.30 | **-5.74** | -7.3 / -6.1 / -2.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-6.28** | -8.2 / -6.3 / -4.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 04:04 AEDT`
- **Settled pre-outcome intervals:** `73`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,412.01` vs AEMO Baseline `A$46,162.16` (**+7,249.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,910.88` vs AEMO Baseline `A$45,653.68` (**+7,257.20**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.23 | 4.36 | -47.0% |
| QLD1 | 5.36 | 4.07 | -24.2% |
| SA1 | 57.57 | 13.48 | -76.6% |
| TAS1 | 17.48 | 5.97 | -65.8% |
| VIC1 | 18.94 | 6.05 | -68.1% |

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
