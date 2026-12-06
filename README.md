# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T04:50:00+11:00`
- **Published (Sydney):** `2026-12-07T04:42:11.451050+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `eee81550c298df2a84323b6e59590df9b87f80b07be4d543271fd138da69cad7`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0450.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 110.87 | **110.69** | 102.2 / 111.1 / 118.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **111.21** | 104.1 / 111.4 / 118.0 | +0.0 MW | +0.0 MW |
| **SA1** | 49.77 | **23.82** | -9.8 / 25.1 / 54.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-6.13** | -8.4 / -6.8 / -1.4 | -100.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-5.57** | -8.6 / -5.7 / -1.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 04:34 AEDT`
- **Settled pre-outcome intervals:** `77`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,472.93` vs AEMO Baseline `A$41,315.77` (**+12,157.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,963.46` vs AEMO Baseline `A$40,748.47` (**+12,214.99**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.01 | 4.36 | -45.6% |
| QLD1 | 5.35 | 4.10 | -23.4% |
| SA1 | 57.70 | 13.66 | -76.3% |
| TAS1 | 16.73 | 5.76 | -65.6% |
| VIC1 | 18.11 | 5.85 | -67.7% |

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
