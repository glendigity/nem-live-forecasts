# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T12:10:00+11:00`
- **Published (Sydney):** `2026-12-15T12:02:09.828163+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `243c79237a3990bc012dc853dc1a8833bd23ae20e4bd905d67b987a3df9368cf`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.52 | **108.99** | 95.9 / 109.1 / 122.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.63 | **92.59** | 82.5 / 92.6 / 103.0 | +0.0 MW | +0.0 MW |
| **SA1** | 170.10 | **155.67** | 118.8 / 159.4 / 181.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 1.18 | **0.89** | -3.8 / 0.8 / 5.9 | -100.0 MW | -100.0 MW |
| **VIC1** | -44.35 | **-11.53** | -28.1 / -13.4 / 9.7 | +0.0 MW | -100.0 MW |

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
