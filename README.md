# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T23:05:00+11:00`
- **Published (Sydney):** `2026-12-10T22:57:12.107236+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `4eeb5862f7abd723d13a78c18271354437cc9413772d35fa047c4b2c23a911d8`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-2305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 182.01 | **169.04** | 151.8 / 169.8 / 184.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 179.30 | **181.46** | 165.3 / 181.0 / 198.8 | +100.0 MW | +0.0 MW |
| **SA1** | 116.00 | **119.28** | 109.6 / 118.6 / 130.8 | +100.0 MW | +0.0 MW |
| **TAS1** | 73.69 | **75.65** | 69.7 / 75.5 / 82.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 82.68 | **87.25** | 77.1 / 86.4 / 99.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `702`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$202,182.97` vs AEMO Baseline `A$172,018.63` (**+30,164.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$196,735.68` vs AEMO Baseline `A$167,319.40` (**+29,416.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,034.46` vs AEMO Baseline `A$6,678.22` (**-643.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$240,505.66` (`787.8 MWh`) vs AEMO Baseline `A$207,070.81` (`739.3 MWh`) (**+33,434.85**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.63 | 11.21 | -3.7% |
| QLD1 | 11.87 | 9.97 | -16.0% |
| SA1 | 27.16 | 17.41 | -35.9% |
| TAS1 | 12.21 | 9.69 | -20.7% |
| VIC1 | 13.62 | 10.77 | -20.9% |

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
