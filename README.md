# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T02:10:00+11:00`
- **Published (Sydney):** `2026-12-14T02:02:07.792905+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `506654a7bcf50d00ca7c1d889aa8eadf4b17d09cd024a12f00a3f4dae3563d6d`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.72 | **143.90** | 134.0 / 143.5 / 155.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 116.54 | **122.12** | 114.6 / 121.8 / 130.6 | +0.0 MW | +0.0 MW |
| **SA1** | 122.81 | **131.73** | 120.7 / 130.7 / 145.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 100.20 | **100.97** | 95.7 / 100.8 / 107.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 120.02 | **121.65** | 113.5 / 121.7 / 129.8 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1581` (`v3`: 825 · `v4`: 756)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$605,651.04` vs AEMO Baseline `A$479,644.78` (**+126,006.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$593,269.06` vs AEMO Baseline `A$467,578.28` (**+125,690.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,404.34` vs AEMO Baseline `A$19,157.12` (**-1,752.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$585,433.63` (`318.9 MWh`) vs AEMO Baseline `A$455,366.34` (`271.0 MWh`) (**+130,067.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.16 | 11.32 | -20.0% |
| QLD1 | 14.57 | 10.88 | -25.3% |
| SA1 | 28.15 | 19.65 | -30.2% |
| TAS1 | 14.11 | 12.12 | -14.1% |
| VIC1 | 17.75 | 13.90 | -21.7% |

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
