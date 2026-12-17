# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T19:30:00+11:00`
- **Published (Sydney):** `2026-12-17T19:22:10.270807+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `7a33adc60ba193fc68faf46dbd72231888b3572f0e17a10aad22526322067bab`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.01 | **154.97** | 139.5 / 154.8 / 171.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 158.61 | **166.71** | 150.6 / 165.3 / 187.2 | +0.0 MW | +0.0 MW |
| **SA1** | 62.67 | **82.48** | 61.3 / 80.4 / 109.7 | +0.0 MW | -100.0 MW |
| **TAS1** | 37.11 | **54.33** | 38.0 / 52.1 / 77.4 | +0.0 MW | -100.0 MW |
| **VIC1** | 15.00 | **19.66** | 10.5 / 18.8 / 31.4 | +0.0 MW | +0.0 MW |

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
