# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T12:20:00+11:00`
- **Published (Sydney):** `2026-12-13T12:12:09.471728+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `c3abdad374b0351b3d408b95b4a5560c034e9f447f09d0f51c9f955202d82aa8`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.68 | **95.86** | 82.3 / 96.3 / 108.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.64 | **91.26** | 81.8 / 91.2 / 101.2 | +0.0 MW | +0.0 MW |
| **SA1** | 87.51 | **107.96** | 75.7 / 102.7 / 158.0 | -100.0 MW | +0.0 MW |
| **TAS1** | 118.56 | **112.76** | 91.2 / 115.0 / 127.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 118.03 | **117.64** | 98.3 / 118.2 / 135.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1421` (`v3`: 825 · `v4`: 596)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$579,311.19` vs AEMO Baseline `A$468,029.25` (**+111,281.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$568,505.77` vs AEMO Baseline `A$457,688.46` (**+110,817.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,582.99` vs AEMO Baseline `A$17,001.10` (**-1,418.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$544,563.14` (`76.8 MWh`) vs AEMO Baseline `A$432,368.43` (`46.1 MWh`) (**+112,194.71**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.77 | 11.33 | -17.7% |
| QLD1 | 14.51 | 10.92 | -24.8% |
| SA1 | 27.53 | 19.76 | -28.2% |
| TAS1 | 13.98 | 12.02 | -14.1% |
| VIC1 | 17.72 | 14.03 | -20.8% |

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
