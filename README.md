# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T00:05:00+11:00`
- **Published (Sydney):** `2026-12-10T23:57:10.967737+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `4116f2e999233ea5329c72fa5b93b038c293db87da09b11db2f8fae4284be7bf`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.10 | **155.68** | 142.0 / 155.2 / 171.1 | +100.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **153.71** | 141.4 / 152.5 / 169.5 | +100.0 MW | +0.0 MW |
| **SA1** | 105.60 | **107.42** | 99.3 / 107.3 / 115.8 | +100.0 MW | +0.0 MW |
| **TAS1** | 84.26 | **81.92** | 69.7 / 83.0 / 90.7 | +100.0 MW | +0.0 MW |
| **VIC1** | 94.89 | **94.43** | 83.6 / 94.9 / 103.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `714`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$211,931.95` vs AEMO Baseline `A$178,421.20` (**+33,510.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$206,417.99` vs AEMO Baseline `A$173,688.64` (**+32,729.36**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,093.39` vs AEMO Baseline `A$6,750.42` (**-657.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$238,039.01` (`715.5 MWh`) vs AEMO Baseline `A$205,733.79` (`703.1 MWh`) (**+32,305.22**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.72 | 11.21 | -4.3% |
| QLD1 | 12.02 | 10.00 | -16.8% |
| SA1 | 26.99 | 17.29 | -35.9% |
| TAS1 | 12.16 | 9.66 | -20.5% |
| VIC1 | 13.61 | 10.76 | -20.9% |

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
