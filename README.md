# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T01:00:00+11:00`
- **Published (Sydney):** `2026-12-11T00:52:08.084806+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `dbddc13655bdbde43baa6adc866f7d6d73749b0d67f577fab442ed33529d490f`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 157.00 | **159.27** | 144.5 / 159.5 / 173.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **148.78** | 137.3 / 148.1 / 162.1 | +100.0 MW | +0.0 MW |
| **SA1** | 109.85 | **113.42** | 103.7 / 113.0 / 124.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 84.96 | **85.52** | 77.8 / 85.8 / 92.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.33 | **96.95** | 87.1 / 96.9 / 106.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `726`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$231,104.34` vs AEMO Baseline `A$181,590.40` (**+49,513.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$225,423.72` vs AEMO Baseline `A$176,841.17` (**+48,582.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,138.98` vs AEMO Baseline `A$6,816.45` (**-677.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$234,825.37` (`534.7 MWh`) vs AEMO Baseline `A$205,410.07` (`685.1 MWh`) (**+29,415.30**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.93 | 11.41 | -4.4% |
| QLD1 | 12.24 | 10.24 | -16.3% |
| SA1 | 26.78 | 17.18 | -35.8% |
| TAS1 | 12.09 | 9.63 | -20.4% |
| VIC1 | 13.58 | 10.75 | -20.8% |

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
