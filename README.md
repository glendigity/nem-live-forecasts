# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T10:00:00+11:00`
- **Published (Sydney):** `2026-12-13T09:52:07.918579+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `77d385be4eb02b6854b0cfa1ebe2e162462786d1fc50ae638c6ee8838f9d6b36`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.22 | **74.70** | 64.0 / 75.1 / 84.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.53 | **68.90** | 60.1 / 69.1 / 77.2 | +0.0 MW | +0.0 MW |
| **SA1** | 55.13 | **55.79** | 35.4 / 55.9 / 76.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.81 | **73.30** | 66.8 / 73.6 / 78.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 70.37 | **69.04** | 58.2 / 69.7 / 77.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1391` (`v3`: 825 · `v4`: 566)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$580,252.32` vs AEMO Baseline `A$469,289.64` (**+110,962.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$569,455.23` vs AEMO Baseline `A$458,999.38` (**+110,455.85**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,240.64` vs AEMO Baseline `A$16,714.61` (**-1,473.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$549,801.99` (`69.1 MWh`) vs AEMO Baseline `A$438,256.93` (`34.0 MWh`) (**+111,545.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.97 | 11.48 | -17.8% |
| QLD1 | 14.69 | 11.03 | -24.9% |
| SA1 | 27.58 | 19.92 | -27.8% |
| TAS1 | 14.17 | 12.17 | -14.1% |
| VIC1 | 17.96 | 14.19 | -21.0% |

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
