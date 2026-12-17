# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T17:25:00+11:00`
- **Published (Sydney):** `2026-12-17T17:18:24.760073+11:00` (**`+96s`** before interval start)
- **SHA-256 Digest:** `6df33315d40756f1f3f8fb1c4dd3acb8915ad5f0e1967e342b5543afe47381ab`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1725.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 135.81 | **135.13** | 117.1 / 135.3 / 152.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 121.57 | **125.45** | 107.7 / 124.6 / 146.2 | +0.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-6.62** | -15.8 / -5.6 / -1.3 | -100.0 MW | +0.0 MW |
| **TAS1** | 30.03 | **-0.90** | -20.6 / -0.9 / 19.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.51 | **-8.34** | -15.5 / -7.7 / -3.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2282` (`v3`: 825 · `v4`: 1457)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,137,519.23` vs AEMO Baseline `A$926,072.56` (**+211,446.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,120,715.86` vs AEMO Baseline `A$908,910.65` (**+211,805.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,712.12` vs AEMO Baseline `A$33,485.96` (**-4,773.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,133,292.04` (`339.2 MWh`) vs AEMO Baseline `A$931,893.02` (`428.7 MWh`) (**+201,399.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.77 | 11.48 | -31.5% |
| QLD1 | 14.82 | 10.77 | -27.3% |
| SA1 | 45.58 | 38.44 | -15.7% |
| TAS1 | 15.87 | 12.35 | -22.2% |
| VIC1 | 16.07 | 12.93 | -19.5% |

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
