# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T17:15:00+11:00`
- **Published (Sydney):** `2026-12-09T17:07:58.286791+11:00` (**`+122s`** before interval start)
- **SHA-256 Digest:** `eea8d2ee64eba97d2e6e69080828bfb884183699471768884711d00a79439ad2`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1715.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 2.45 | **13.79** | 4.1 / 11.0 / 33.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **61.60** | 40.3 / 61.2 / 85.0 | -100.0 MW | -100.0 MW |
| **SA1** | -101.02 | **-71.46** | -98.7 / -70.6 / -46.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.04 | **2.60** | -2.0 / 2.3 / 8.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -66.00 | **-141.68** | -200.2 / -143.3 / -76.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `348`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$122,993.52` vs AEMO Baseline `A$102,621.79` (**+20,371.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$119,928.02` vs AEMO Baseline `A$99,900.47` (**+20,027.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,899.61` vs AEMO Baseline `A$3,322.91` (**-423.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$135,896.01` (`767.5 MWh`) vs AEMO Baseline `A$111,892.16` (`823.9 MWh`) (**+24,003.85**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.17 | 9.70 | -4.6% |
| QLD1 | 10.43 | 8.23 | -21.1% |
| SA1 | 17.99 | 13.00 | -27.7% |
| TAS1 | 14.71 | 11.41 | -22.4% |
| VIC1 | 13.51 | 9.68 | -28.3% |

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
