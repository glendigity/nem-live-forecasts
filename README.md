# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T20:25:00+11:00`
- **Published (Sydney):** `2026-12-09T20:17:11.649455+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `03631e480b67009d36fd700035c51229a5e536ae315ead66ed4066fb9a76e829`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2025.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **118.57** | 108.6 / 118.3 / 129.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.28 | **113.06** | 104.8 / 112.6 / 122.7 | +0.0 MW | +0.0 MW |
| **SA1** | 87.03 | **37.68** | 2.0 / 34.3 / 85.6 | +0.0 MW | +100.0 MW |
| **TAS1** | -0.73 | **3.02** | -4.6 / 1.4 / 16.4 | -100.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **6.53** | -2.6 / 4.9 / 20.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `384`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,658.08` vs AEMO Baseline `A$101,882.07` (**+19,776.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,338.16` vs AEMO Baseline `A$98,952.41` (**+19,385.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,364.58` vs AEMO Baseline `A$3,904.62` (**-540.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$146,710.05` (`935.1 MWh`) vs AEMO Baseline `A$119,583.52` (`915.7 MWh`) (**+27,126.53**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.70 | 10.19 | -4.8% |
| QLD1 | 10.54 | 8.55 | -18.9% |
| SA1 | 18.01 | 12.74 | -29.3% |
| TAS1 | 14.21 | 11.17 | -21.4% |
| VIC1 | 14.71 | 11.51 | -21.8% |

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
