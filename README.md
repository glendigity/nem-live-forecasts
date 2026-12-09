# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T07:50:00+11:00`
- **Published (Sydney):** `2026-12-10T07:42:11.715668+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `d85824d934c4f25abc72696750694e164831367399584950c43125133dbaf615`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.21 | **70.05** | 58.5 / 70.6 / 79.7 | +0.0 MW | +100.0 MW |
| **QLD1** | 70.97 | **67.69** | 54.2 / 68.3 / 79.1 | +0.0 MW | +18.7 MW |
| **SA1** | 138.00 | **95.85** | 39.8 / 92.8 / 163.5 | +12.7 MW | +0.0 MW |
| **TAS1** | 0.12 | **0.84** | -2.0 / 0.7 / 4.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -2.08 | **-0.52** | -4.8 / -0.8 / 4.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `522`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$172,334.59` vs AEMO Baseline `A$134,816.75` (**+37,517.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$168,356.00` vs AEMO Baseline `A$131,428.76` (**+36,927.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,834.12` vs AEMO Baseline `A$4,416.62` (**-582.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$155,219.20` (`419.9 MWh`) vs AEMO Baseline `A$124,734.64` (`485.4 MWh`) (**+30,484.56**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.44 | 9.56 | -8.4% |
| QLD1 | 10.01 | 7.90 | -21.1% |
| SA1 | 17.49 | 12.04 | -31.1% |
| TAS1 | 11.61 | 9.39 | -19.1% |
| VIC1 | 12.09 | 10.23 | -15.3% |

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
