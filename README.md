# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T07:20:00+11:00`
- **Published (Sydney):** `2026-12-12T07:12:11.635154+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `3daaa526010d592d1756d6cb3bf7434a90b062f2e4d2454bbb166dc8fdc37430`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0720.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **70.97** | 54.4 / 70.8 / 87.9 | -100.0 MW | +0.0 MW |
| **QLD1** | 74.99 | **68.71** | 51.8 / 68.5 / 85.9 | -100.0 MW | +0.0 MW |
| **SA1** | 99.44 | **96.30** | 71.3 / 95.9 / 121.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 56.48 | **52.56** | 38.6 / 53.4 / 63.8 | +85.0 MW | +0.0 MW |
| **VIC1** | 35.85 | **29.73** | 16.7 / 30.0 / 41.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1088` (`v3`: 825 · `v4`: 263)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$428,116.83` vs AEMO Baseline `A$340,671.25` (**+87,445.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$419,394.49` vs AEMO Baseline `A$332,279.43` (**+87,115.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,724.51` vs AEMO Baseline `A$10,748.23` (**-1,023.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$388,969.92` (`38.4 MWh`) vs AEMO Baseline `A$309,564.25` (`103.3 MWh`) (**+79,405.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.65 | 11.84 | -13.3% |
| QLD1 | 14.64 | 11.31 | -22.7% |
| SA1 | 24.76 | 16.65 | -32.8% |
| TAS1 | 13.49 | 10.61 | -21.3% |
| VIC1 | 17.40 | 13.07 | -24.9% |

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
