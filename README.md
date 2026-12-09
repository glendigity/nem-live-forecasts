# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T21:45:00+11:00`
- **Published (Sydney):** `2026-12-09T21:37:07.785192+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `e274ecedd2bc4ba76804b351bf65547da801127a0512d1f3c509e02745158e49`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2145.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 119.92 | **118.10** | 109.9 / 118.5 / 125.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 115.15 | **119.54** | 112.5 / 119.4 / 127.2 | +0.0 MW | +0.0 MW |
| **SA1** | 60.58 | **61.41** | 54.2 / 61.6 / 67.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.14 | **6.94** | 0.5 / 5.0 / 20.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **6.92** | 1.5 / 5.5 / 16.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `402`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,518.11` vs AEMO Baseline `A$102,411.06` (**+19,107.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,111.66` vs AEMO Baseline `A$99,456.40` (**+18,655.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,434.49` vs AEMO Baseline `A$3,978.10` (**-543.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$148,738.81` (`998.2 MWh`) vs AEMO Baseline `A$122,162.59` (`905.3 MWh`) (**+26,576.21**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.71 | 10.21 | -4.7% |
| QLD1 | 10.44 | 8.54 | -18.2% |
| SA1 | 18.61 | 12.94 | -30.4% |
| TAS1 | 13.71 | 10.91 | -20.4% |
| VIC1 | 14.25 | 11.36 | -20.3% |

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
