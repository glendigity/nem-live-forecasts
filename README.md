# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T18:40:00+11:00`
- **Published (Sydney):** `2026-12-09T18:32:16.455089+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `9e7ad6400e4232f715a4cde23b0dd3563933519d594b8f07e7d76a3f78e0e1bf`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.29 | **113.24** | 98.9 / 111.8 / 132.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 104.73 | **125.64** | 110.1 / 122.6 / 151.2 | +0.0 MW | -100.0 MW |
| **SA1** | -7.01 | **-5.90** | -9.8 / -6.1 / -1.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -17.39 | **-15.72** | -20.9 / -15.9 / -9.6 | -100.0 MW | -100.0 MW |
| **VIC1** | -16.43 | **-17.06** | -23.5 / -16.5 / -12.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `360`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$123,767.66` vs AEMO Baseline `A$102,632.09` (**+21,135.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$120,590.89` vs AEMO Baseline `A$99,810.76` (**+20,780.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,260.94` vs AEMO Baseline `A$3,690.61` (**-429.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$141,680.42` (`819.9 MWh`) vs AEMO Baseline `A$115,681.23` (`849.2 MWh`) (**+25,999.19**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.86 | 10.24 | -5.6% |
| QLD1 | 10.78 | 8.47 | -21.4% |
| SA1 | 17.87 | 13.03 | -27.1% |
| TAS1 | 14.78 | 11.55 | -21.9% |
| VIC1 | 15.57 | 12.10 | -22.3% |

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
