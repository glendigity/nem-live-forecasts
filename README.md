# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T02:10:00+11:00`
- **Published (Sydney):** `2026-12-09T02:02:09.279101+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `5302f8bca036ca84066563201f52f0e258603e07ee087eb224910b4fdadc8f84`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.33 | **87.54** | 82.4 / 87.2 / 93.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 73.52 | **78.43** | 73.7 / 78.1 / 84.3 | +0.0 MW | +0.0 MW |
| **SA1** | 81.30 | **88.30** | 78.2 / 87.3 / 101.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.46 | **74.30** | 68.6 / 74.6 / 78.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.51 | **82.39** | 74.7 / 82.1 / 91.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `173`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$28,993.71` vs AEMO Baseline `A$27,172.25` (**+1,821.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$27,648.40` vs AEMO Baseline `A$25,903.67` (**+1,744.73**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,839.61` vs AEMO Baseline `A$2,074.45` (**-234.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$64,988.94` (`967.5 MWh`) vs AEMO Baseline `A$49,241.27` (`779.2 MWh`) (**+15,747.67**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.38 | 8.19 | -12.6% |
| QLD1 | 7.92 | 6.38 | -19.4% |
| SA1 | 8.94 | 5.65 | -36.8% |
| TAS1 | 21.13 | 13.23 | -37.4% |
| VIC1 | 19.79 | 12.48 | -36.9% |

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
