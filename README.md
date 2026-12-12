# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T09:05:00+11:00`
- **Published (Sydney):** `2026-12-13T08:57:15.297062+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `467cfc36f3d914fa4c90a0457ca7dfe2f47db6d092a0301b4fcbb8b352d1923e`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0905.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.92 | **72.39** | 63.2 / 72.4 / 82.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.22 | **49.59** | 39.3 / 48.5 / 63.9 | -100.0 MW | +0.0 MW |
| **SA1** | 69.42 | **71.95** | 57.3 / 72.2 / 86.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.28 | **73.54** | 68.4 / 73.6 / 78.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 68.11 | **68.02** | 58.1 / 68.4 / 76.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1379` (`v3`: 825 · `v4`: 554)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$581,139.92` vs AEMO Baseline `A$467,115.41` (**+114,024.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$570,359.49` vs AEMO Baseline `A$456,855.98` (**+113,503.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,044.72` vs AEMO Baseline `A$16,533.90` (**-1,489.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$556,387.23` (`53.8 MWh`) vs AEMO Baseline `A$445,326.81` (`67.5 MWh`) (**+111,060.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.05 | 11.54 | -17.9% |
| QLD1 | 14.75 | 11.07 | -25.0% |
| SA1 | 27.64 | 19.96 | -27.8% |
| TAS1 | 14.20 | 12.19 | -14.1% |
| VIC1 | 18.02 | 14.22 | -21.1% |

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
