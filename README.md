# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T22:20:00+11:00`
- **Published (Sydney):** `2026-12-16T22:12:55.890567+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `97a497b927ccd3a66624e735457c3f8edd2364c7236ddb99ef9669501ea958ea`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 121.80 | **121.55** | 112.0 / 121.3 / 132.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.73 | **122.66** | 113.7 / 122.1 / 133.4 | +0.0 MW | +0.0 MW |
| **SA1** | 262.00 | **263.99** | 224.2 / 262.8 / 307.6 | -100.0 MW | -100.0 MW |
| **TAS1** | 122.25 | **136.74** | 118.7 / 134.1 / 163.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 137.67 | **160.38** | 139.5 / 156.9 / 191.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2059` (`v3`: 825 · `v4`: 1234)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,083,553.01` vs AEMO Baseline `A$908,619.62` (**+174,933.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,067,998.95` vs AEMO Baseline `A$892,913.25` (**+175,085.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,707.13` vs AEMO Baseline `A$30,256.22` (**-4,549.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,084,543.49` (`491.7 MWh`) vs AEMO Baseline `A$900,052.09` (`406.5 MWh`) (**+184,491.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.46 | 11.41 | -30.7% |
| QLD1 | 14.01 | 10.27 | -26.7% |
| SA1 | 49.33 | 41.61 | -15.7% |
| TAS1 | 14.76 | 12.11 | -18.0% |
| VIC1 | 16.73 | 13.17 | -21.3% |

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
