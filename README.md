# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T21:05:00+11:00`
- **Published (Sydney):** `2026-12-17T20:57:16.108780+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `e4db20088f673e5271cfa4d5065f50edfdea9b18711732fbbad096019909be78`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 171.89 | **166.03** | 150.4 / 165.9 / 182.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 163.99 | **170.33** | 156.2 / 169.6 / 186.3 | +0.0 MW | +0.0 MW |
| **SA1** | 120.01 | **120.64** | 106.8 / 121.0 / 132.9 | +100.0 MW | +0.0 MW |
| **TAS1** | 87.83 | **88.23** | 81.1 / 88.3 / 95.1 | +0.0 MW | +100.0 MW |
| **VIC1** | 35.96 | **41.98** | 32.3 / 41.0 / 54.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2322` (`v3`: 825 · `v4`: 1497)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,141,945.39` vs AEMO Baseline `A$909,638.85` (**+232,306.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,124,725.35` vs AEMO Baseline `A$892,026.94` (**+232,698.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,928.94` vs AEMO Baseline `A$33,711.11` (**-4,782.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,151,948.51` (`539.4 MWh`) vs AEMO Baseline `A$952,494.85` (`693.1 MWh`) (**+199,453.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.72 | 11.46 | -31.4% |
| QLD1 | 14.75 | 10.75 | -27.1% |
| SA1 | 45.01 | 37.91 | -15.8% |
| TAS1 | 15.89 | 12.25 | -22.9% |
| VIC1 | 16.03 | 12.87 | -19.7% |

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
