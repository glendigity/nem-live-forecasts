# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T00:35:00+11:00`
- **Published (Sydney):** `2026-12-07T00:27:12.205119+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `11c0b728f32dc0fc771850f507e707b48255d10069eafad77f8e4c838d7fac3a`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **108.99** | 99.0 / 109.8 / 116.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 106.06 | **104.11** | 96.0 / 104.7 / 110.6 | +0.0 MW | +0.0 MW |
| **SA1** | 76.05 | **59.28** | 43.5 / 59.3 / 75.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.00 | **0.91** | -0.6 / 0.6 / 3.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.00 | **0.33** | -2.2 / 0.4 / 2.7 | +0.0 MW | +70.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 00:04 AEDT`
- **Settled pre-outcome intervals:** `28`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,259.49` vs AEMO Baseline `A$44,761.14` (**+8,498.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,779.44` vs AEMO Baseline `A$44,366.83` (**+8,412.61**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.06 | 5.58 | -44.6% |
| QLD1 | 7.17 | 4.75 | -33.8% |
| SA1 | 110.75 | 22.08 | -80.1% |
| TAS1 | 39.86 | 10.95 | -72.5% |
| VIC1 | 46.97 | 13.97 | -70.3% |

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
