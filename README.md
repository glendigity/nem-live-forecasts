# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T15:15:00+11:00`
- **Published (Sydney):** `2026-12-09T15:08:14.107838+11:00` (**`+106s`** before interval start)
- **SHA-256 Digest:** `f372ca59cc4b1c9af939838e498bcec117edbf164f5f9f94f43b4863938c6547`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1515.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 5.70 | **18.02** | -4.7 / 16.6 / 46.2 | +0.0 MW | -100.0 MW |
| **QLD1** | 5.30 | **45.12** | -1.2 / 38.8 / 112.2 | +0.0 MW | -100.0 MW |
| **SA1** | -290.68 | **-214.47** | -371.6 / -194.3 / -112.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -0.09 | **-2.40** | -11.7 / -1.4 / 3.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -63.60 | **-61.59** | -70.1 / -61.2 / -54.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `324`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,775.60` vs AEMO Baseline `A$100,411.06` (**+21,364.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,937.06` vs AEMO Baseline `A$97,981.40` (**+20,955.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,495.22` vs AEMO Baseline `A$2,861.16` (**-365.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$122,678.98` (`658.5 MWh`) vs AEMO Baseline `A$99,104.55` (`672.1 MWh`) (**+23,574.44**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.74 | 9.03 | -7.3% |
| QLD1 | 9.01 | 7.54 | -16.3% |
| SA1 | 15.50 | 11.06 | -28.7% |
| TAS1 | 15.79 | 12.18 | -22.8% |
| VIC1 | 14.13 | 9.92 | -29.8% |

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
