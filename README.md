# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T20:00:00+11:00`
- **Published (Sydney):** `2026-12-08T19:52:07.903960+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `8b46dac15d0f82fbf70852d1e8a22c8403921f593dd653e4784bd8d558b28705`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-2000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 117.04 | **114.79** | 106.4 / 114.6 / 124.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.49 | **105.91** | 99.2 / 105.3 / 114.5 | +100.0 MW | +0.0 MW |
| **SA1** | 116.00 | **108.56** | 92.4 / 109.0 / 123.2 | +100.0 MW | +0.0 MW |
| **TAS1** | 106.28 | **97.02** | 80.3 / 97.8 / 111.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 115.40 | **106.42** | 92.2 / 106.7 / 119.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `95`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$28,167.64` vs AEMO Baseline `A$27,172.25` (**+995.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$26,830.67` vs AEMO Baseline `A$25,903.67` (**+926.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,574.39` vs AEMO Baseline `A$1,774.59` (**-200.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$73,478.43` (`976.5 MWh`) vs AEMO Baseline `A$53,887.75` (`779.2 MWh`) (**+19,590.68**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.17 | 11.30 | -14.2% |
| QLD1 | 11.13 | 8.43 | -24.2% |
| SA1 | 9.68 | 5.75 | -40.6% |
| TAS1 | 33.21 | 19.59 | -41.0% |
| VIC1 | 30.07 | 17.75 | -41.0% |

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
