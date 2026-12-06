# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T04:10:00+11:00`
- **Published (Sydney):** `2026-12-07T04:02:08.462696+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `141e380bd69f382c0b32d10e9c941796e174452f97e69ff83a98f54c7391deeb`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.10 | **94.48** | 87.5 / 94.7 / 100.9 | +0.0 MW | -100.0 MW |
| **QLD1** | 93.83 | **96.95** | 91.5 / 96.8 / 103.1 | +0.0 MW | +0.0 MW |
| **SA1** | 57.17 | **13.33** | -10.2 / 10.2 / 44.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.84 | **-6.71** | -9.1 / -7.5 / -1.3 | -100.0 MW | -100.0 MW |
| **VIC1** | -8.38 | **-7.61** | -9.8 / -7.7 / -5.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 03:34 AEDT`
- **Settled pre-outcome intervals:** `68`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,412.01` vs AEMO Baseline `A$47,697.69` (**+5,714.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,910.88` vs AEMO Baseline `A$47,205.88` (**+5,705.00**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.44 | 4.56 | -45.9% |
| QLD1 | 5.68 | 4.22 | -25.6% |
| SA1 | 59.55 | 13.58 | -77.2% |
| TAS1 | 18.64 | 6.19 | -66.8% |
| VIC1 | 20.19 | 6.32 | -68.7% |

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
