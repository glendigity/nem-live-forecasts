# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T13:20:00+11:00`
- **Published (Sydney):** `2026-12-09T13:12:49.568314+11:00` (**`+131s`** before interval start)
- **SHA-256 Digest:** `9bb864799952ea69e9b943f46cb29a0a3971388370211b63fdfab393df2347b3`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 43.41 | **44.83** | 30.5 / 45.5 / 56.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 38.81 | **38.13** | 27.3 / 38.3 / 48.3 | -100.0 MW | -100.0 MW |
| **SA1** | -140.00 | **-115.42** | -154.2 / -115.1 / -76.8 | -100.0 MW | -100.0 MW |
| **TAS1** | -0.09 | **0.21** | -6.2 / 0.7 / 4.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -68.41 | **-59.22** | -71.4 / -59.2 / -46.9 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `301`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$89,867.86` vs AEMO Baseline `A$68,373.45` (**+21,494.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$87,457.53` vs AEMO Baseline `A$66,327.32` (**+21,130.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,391.31` vs AEMO Baseline `A$2,750.06` (**-358.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$88,088.78` (`313.9 MWh`) vs AEMO Baseline `A$66,312.34` (`402.1 MWh`) (**+21,776.44**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.02 | 9.14 | -8.8% |
| QLD1 | 8.13 | 6.89 | -15.3% |
| SA1 | 12.60 | 8.52 | -32.4% |
| TAS1 | 14.49 | 10.57 | -27.0% |
| VIC1 | 14.99 | 10.44 | -30.4% |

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
