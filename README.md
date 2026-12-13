# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T20:55:00+11:00`
- **Published (Sydney):** `2026-12-13T20:47:48.369084+11:00` (**`+132s`** before interval start)
- **SHA-256 Digest:** `4dca41f418d59cadd6249dd36c1fcd791d6aa29d17957bf4c37c6ee78a72ca6a`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-2055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 187.40 | **180.18** | 165.5 / 180.4 / 194.6 | +100.0 MW | +0.0 MW |
| **QLD1** | 160.45 | **164.89** | 153.5 / 164.6 / 177.0 | +100.0 MW | +0.0 MW |
| **SA1** | 101.59 | **108.77** | 99.3 / 107.7 / 121.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.20 | **74.35** | 70.1 / 74.1 / 79.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.52 | **80.98** | 73.0 / 80.9 / 89.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1522` (`v3`: 825 · `v4`: 697)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$558,495.27` vs AEMO Baseline `A$434,821.35` (**+123,673.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$546,508.29` vs AEMO Baseline `A$423,141.52` (**+123,366.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,084.28` vs AEMO Baseline `A$18,816.88` (**-1,732.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$595,116.47` (`663.7 MWh`) vs AEMO Baseline `A$468,240.38` (`606.7 MWh`) (**+126,876.09**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.13 | 11.41 | -19.2% |
| QLD1 | 14.76 | 11.04 | -25.2% |
| SA1 | 28.72 | 20.09 | -30.0% |
| TAS1 | 14.28 | 12.27 | -14.1% |
| VIC1 | 17.94 | 14.11 | -21.3% |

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
