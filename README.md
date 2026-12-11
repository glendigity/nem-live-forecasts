# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T08:10:00+11:00`
- **Published (Sydney):** `2026-12-12T08:02:21.191224+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `e315bb82816cad717f7da7609eb4b2ce6a896f18acd2c03829b3fa31e49795fb`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.51 | **55.72** | 46.5 / 55.2 / 66.7 | -100.0 MW | +0.0 MW |
| **QLD1** | 47.30 | **51.28** | 43.5 / 50.6 / 61.3 | -100.0 MW | +0.0 MW |
| **SA1** | 147.00 | **206.37** | 73.8 / 181.3 / 418.0 | +0.0 MW | +100.0 MW |
| **TAS1** | 43.29 | **42.82** | 36.1 / 42.8 / 49.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 25.13 | **22.92** | 13.5 / 23.5 / 30.6 | +0.0 MW | +0.0 MW |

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
