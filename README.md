# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T08:00:00+11:00`
- **Published (Sydney):** `2026-12-12T07:52:10.425826+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `9fa517eeab07eb1109611943b679211f92d731f2021c0b3a225ab44f75a0b684`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0800.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 60.86 | **57.84** | 46.6 / 58.2 / 67.8 | -100.0 MW | +0.0 MW |
| **QLD1** | 55.53 | **54.97** | 45.5 / 55.0 / 64.3 | -100.0 MW | +0.0 MW |
| **SA1** | 319.66 | **387.93** | 199.5 / 354.2 / 683.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 54.92 | **58.51** | 43.7 / 57.7 / 76.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **16.42** | 8.4 / 16.1 / 25.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1094` (`v3`: 825 · `v4`: 269)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$425,764.36` vs AEMO Baseline `A$340,671.25` (**+85,093.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$416,976.61` vs AEMO Baseline `A$332,279.43` (**+84,697.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,799.92` vs AEMO Baseline `A$10,833.51` (**-1,033.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$400,675.53` (`67.8 MWh`) vs AEMO Baseline `A$319,998.59` (`103.3 MWh`) (**+80,676.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.65 | 11.80 | -13.6% |
| QLD1 | 14.61 | 11.27 | -22.9% |
| SA1 | 24.66 | 16.59 | -32.7% |
| TAS1 | 13.45 | 10.58 | -21.4% |
| VIC1 | 17.34 | 13.04 | -24.8% |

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
