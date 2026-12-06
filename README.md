# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T03:00:00+11:00`
- **Published (Sydney):** `2026-12-07T02:52:08.187166+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `052e63ffed3779e0c07244265d7e754e11eb962109489f50d63c51d93615a67e`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.44 | **104.19** | 97.3 / 104.7 / 109.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.49 | **103.82** | 98.1 / 104.1 / 108.8 | +0.0 MW | +0.0 MW |
| **SA1** | 21.91 | **13.81** | -2.5 / 15.1 / 26.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-5.64** | -7.8 / -6.2 / -1.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-5.65** | -8.4 / -5.6 / -3.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 02:34 AEDT`
- **Settled pre-outcome intervals:** `58`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,390.51` vs AEMO Baseline `A$47,575.86` (**+5,814.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,892.32` vs AEMO Baseline `A$47,100.71` (**+5,791.61**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.04 | 4.41 | -51.2% |
| QLD1 | 5.52 | 3.92 | -29.0% |
| SA1 | 66.80 | 14.43 | -78.4% |
| TAS1 | 21.77 | 7.03 | -67.7% |
| VIC1 | 23.58 | 7.33 | -68.9% |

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
