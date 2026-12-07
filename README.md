# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T07:45:00+11:00`
- **Published (Sydney):** `2026-12-08T07:37:08.799405+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `b1e84ef7a114a514f0c9d2077e9c89be5d7ad8e691714b8abf80fb8360daab21`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0745.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.06 | **48.23** | 33.6 / 47.6 / 65.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.31 | **39.83** | 31.9 / 40.4 / 46.1 | +0.0 MW | +0.0 MW |
| **SA1** | 14.88 | **-0.03** | -16.6 / -2.6 / 25.1 | +0.0 MW | -100.0 MW |
| **TAS1** | 51.91 | **52.08** | 47.6 / 51.7 / 58.2 | +0.0 MW | +100.0 MW |
| **VIC1** | 56.01 | **52.53** | 40.3 / 53.0 / 63.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `128`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$45,869.49` vs AEMO Baseline `A$25,993.85` (**+19,875.64**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$44,672.44` vs AEMO Baseline `A$24,249.88` (**+20,422.55**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$18,686.35` (`24.4 MWh`) vs AEMO Baseline `A$4,236.64` (`135.6 MWh`) (**+14,449.71**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.97 | 5.75 | -35.9% |
| QLD1 | 7.03 | 5.58 | -20.6% |
| SA1 | 28.53 | 14.40 | -49.5% |
| TAS1 | 9.16 | 7.69 | -16.1% |
| VIC1 | 10.09 | 7.36 | -27.1% |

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
