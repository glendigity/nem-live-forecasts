# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T23:40:00+11:00`
- **Published (Sydney):** `2026-12-11T23:32:09.140412+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `63491adcf307864357339fc12b0012ab10acbe1f589c85f587e2917f58358df6`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-2340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 232.95 | **205.83** | 175.6 / 207.0 / 233.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 195.69 | **191.83** | 166.8 / 192.4 / 214.6 | +0.0 MW | +0.0 MW |
| **SA1** | 174.04 | **169.47** | 146.3 / 169.4 / 192.2 | +0.0 MW | +100.0 MW |
| **TAS1** | 130.75 | **120.22** | 87.5 / 121.5 / 149.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 141.96 | **132.81** | 105.8 / 133.5 / 156.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-11 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1000` (`v3`: 825 · `v4`: 175)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$394,960.21` vs AEMO Baseline `A$292,211.28` (**+102,748.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$386,693.43` vs AEMO Baseline `A$284,365.63` (**+102,327.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,098.57` vs AEMO Baseline `A$9,906.29` (**-807.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$358,813.69` (`265.0 MWh`) vs AEMO Baseline `A$285,888.62` (`428.1 MWh`) (**+72,925.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.27 | 11.66 | -12.1% |
| QLD1 | 13.87 | 10.96 | -20.9% |
| SA1 | 25.17 | 17.04 | -32.3% |
| TAS1 | 13.34 | 10.41 | -22.0% |
| VIC1 | 17.41 | 12.94 | -25.7% |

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
