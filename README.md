# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T00:45:00+11:00`
- **Published (Sydney):** `2026-12-07T00:37:08.434783+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `5c45ccf1404bc3a58a17a31981b869b5633f5345812c0c3486c6263a7919c5b9`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0045.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.65 | **119.30** | 109.1 / 120.3 / 126.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.73 | **113.33** | 104.9 / 113.9 / 120.2 | +0.0 MW | -0.0 MW |
| **SA1** | 69.42 | **52.68** | 34.9 / 53.1 / 69.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -0.00 | **0.58** | -2.1 / 0.4 / 3.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.00 | **0.27** | -3.4 / 0.5 / 3.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 00:34 AEDT`
- **Settled pre-outcome intervals:** `34`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,259.49` vs AEMO Baseline `A$47,329.55` (**+5,929.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,779.44` vs AEMO Baseline `A$46,901.91` (**+5,877.53**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.73 | 5.14 | -47.2% |
| QLD1 | 6.32 | 4.39 | -30.5% |
| SA1 | 95.64 | 19.39 | -79.7% |
| TAS1 | 34.12 | 10.35 | -69.7% |
| VIC1 | 38.96 | 11.56 | -70.3% |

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
