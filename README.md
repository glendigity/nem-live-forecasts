# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T00:40:00+11:00`
- **Published (Sydney):** `2026-12-11T00:32:09.432777+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `37771102b59e7c04305ddafe50b0e7abdf7e9c8836ac7ef962a3e6a01e22acea`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 160.00 | **172.84** | 151.5 / 172.1 / 197.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 143.22 | **167.68** | 146.4 / 165.6 / 194.5 | +0.0 MW | +0.0 MW |
| **SA1** | 112.54 | **118.56** | 105.9 / 118.1 / 132.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 84.96 | **84.44** | 73.2 / 85.0 / 93.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.33 | **97.20** | 84.1 / 97.5 / 109.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `720`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$219,695.30` vs AEMO Baseline `A$178,421.20` (**+41,274.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$214,106.34` vs AEMO Baseline `A$173,688.64` (**+40,417.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,119.43` vs AEMO Baseline `A$6,788.81` (**-669.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$234,439.19` (`634.1 MWh`) vs AEMO Baseline `A$203,613.51` (`703.1 MWh`) (**+30,825.68**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.74 | 11.22 | -4.4% |
| QLD1 | 12.03 | 10.03 | -16.6% |
| SA1 | 26.84 | 17.20 | -35.9% |
| TAS1 | 12.08 | 9.61 | -20.5% |
| VIC1 | 13.55 | 10.72 | -20.9% |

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
