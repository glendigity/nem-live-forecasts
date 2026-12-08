# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T21:25:00+11:00`
- **Published (Sydney):** `2026-12-08T21:17:07.527736+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `dd8ad875474417eebb72c0a398b19ca89260eaac117c9df966a8641d75841b9d`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-2125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.11 | **105.06** | 98.1 / 105.0 / 112.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.15 | **96.36** | 91.0 / 95.9 / 103.4 | +0.0 MW | +0.0 MW |
| **SA1** | 87.03 | **91.50** | 82.7 / 90.4 / 103.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 74.05 | **75.96** | 72.0 / 75.5 / 81.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.90 | **82.36** | 75.5 / 81.8 / 91.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `113`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$28,993.71` vs AEMO Baseline `A$27,172.25` (**+1,821.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$27,648.40` vs AEMO Baseline `A$25,903.67` (**+1,744.73**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,645.22` vs AEMO Baseline `A$1,848.50` (**-203.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$71,819.68` (`967.5 MWh`) vs AEMO Baseline `A$53,014.08` (`779.2 MWh`) (**+18,805.60**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 10.24 | -13.6% |
| QLD1 | 9.89 | 7.83 | -20.8% |
| SA1 | 9.55 | 5.87 | -38.6% |
| TAS1 | 29.02 | 17.38 | -40.1% |
| VIC1 | 26.41 | 15.77 | -40.3% |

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
