# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T11:50:00+11:00`
- **Published (Sydney):** `2026-12-15T11:42:17.703039+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `18cbca6dc26780d4c42e13ab9245dd64f9c95d8d0a52d519b5bc48db73be87e4`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.39 | **101.39** | 87.0 / 102.0 / 114.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.11 | **87.48** | 78.6 / 87.3 / 97.2 | +0.0 MW | +0.0 MW |
| **SA1** | 153.00 | **142.15** | 104.7 / 144.8 / 172.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **42.50** | 10.5 / 33.2 / 101.3 | +100.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **52.63** | 13.9 / 46.9 / 104.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1970` (`v3`: 825 · `v4`: 1145)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,053,583.70` vs AEMO Baseline `A$921,000.89` (**+132,582.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,038,750.67` vs AEMO Baseline `A$905,908.27` (**+132,842.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,799.76` vs AEMO Baseline `A$27,858.84` (**-4,059.07**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,044,616.37` (`421.4 MWh`) vs AEMO Baseline `A$895,082.42` (`219.4 MWh`) (**+149,533.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.79 | 11.52 | -31.4% |
| QLD1 | 13.90 | 10.33 | -25.7% |
| SA1 | 50.66 | 42.71 | -15.7% |
| TAS1 | 14.64 | 11.97 | -18.2% |
| VIC1 | 16.73 | 13.20 | -21.1% |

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
