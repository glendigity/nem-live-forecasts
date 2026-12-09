# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T09:05:00+11:00`
- **Published (Sydney):** `2026-12-10T08:57:39.324135+11:00` (**`+141s`** before interval start)
- **SHA-256 Digest:** `5698301fba52edb7ead95998e84b0da2a1a8143c534d37ca0990899803e6dc31`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0905.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 43.41 | **53.72** | 40.7 / 53.0 / 69.2 | +0.0 MW | -100.0 MW |
| **QLD1** | 42.22 | **53.97** | 39.1 / 52.5 / 73.9 | +0.0 MW | -100.0 MW |
| **SA1** | 2.85 | **6.04** | -0.5 / 5.5 / 14.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.05** | -11.4 / -7.0 / -2.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.48 | **-5.74** | -11.2 / -5.8 / -0.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `534`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$175,727.17` vs AEMO Baseline `A$161,908.49` (**+13,818.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$171,648.77` vs AEMO Baseline `A$158,390.80` (**+13,257.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,894.49` vs AEMO Baseline `A$4,481.44` (**-586.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$158,676.21` (`378.6 MWh`) vs AEMO Baseline `A$145,208.55` (`394.9 MWh`) (**+13,467.67**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.45 | 9.57 | -8.4% |
| QLD1 | 10.03 | 7.94 | -20.8% |
| SA1 | 30.75 | 19.14 | -37.7% |
| TAS1 | 11.40 | 9.23 | -19.0% |
| VIC1 | 11.89 | 10.07 | -15.3% |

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
