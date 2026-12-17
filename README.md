# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T19:10:00+11:00`
- **Published (Sydney):** `2026-12-17T19:02:11.679150+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `b348100112e153787f955f1ba3e8856e0b7cb6c79bfc43c67b0777f3725cc32c`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 144.59 | **152.68** | 132.2 / 151.1 / 178.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 160.44 | **173.96** | 154.2 / 171.8 / 201.0 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **27.73** | -9.2 / 24.8 / 73.4 | -100.0 MW | -100.0 MW |
| **TAS1** | 30.03 | **30.79** | 25.5 / 30.3 / 38.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -5.95 | **19.84** | -4.2 / 18.3 / 47.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2305` (`v3`: 825 · `v4`: 1480)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,132,531.40` vs AEMO Baseline `A$904,990.28` (**+227,541.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,115,403.03` vs AEMO Baseline `A$887,453.37` (**+227,949.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,860.89` vs AEMO Baseline `A$33,632.77` (**-4,771.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,131,832.66` (`622.1 MWh`) vs AEMO Baseline `A$934,308.52` (`757.7 MWh`) (**+197,524.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.76 | 11.50 | -31.4% |
| QLD1 | 14.81 | 10.77 | -27.3% |
| SA1 | 45.17 | 38.09 | -15.7% |
| TAS1 | 15.90 | 12.26 | -22.9% |
| VIC1 | 15.98 | 12.84 | -19.7% |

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
