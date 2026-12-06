# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T00:10:00+11:00`
- **Published (Sydney):** `2026-12-07T00:02:10.135879+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `3215ae671b3d32f171d6a7a92bd106a17c36d53eef4f3430226c3c44a67c55da`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 122.75 | **115.80** | 104.8 / 116.7 / 124.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 105.10 | **105.31** | 95.7 / 106.2 / 112.2 | +0.0 MW | +0.0 MW |
| **SA1** | 76.08 | **64.07** | 48.4 / 64.5 / 78.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.10 | **0.93** | -1.5 / 0.7 / 4.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-0.78** | -4.1 / -0.6 / 2.0 | +0.0 MW | +0.0 MW |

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
