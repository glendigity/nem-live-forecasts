# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T06:10:00+11:00`
- **Published (Sydney):** `2026-12-08T06:02:07.582572+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `fcaaa055f315035a199ca2a765c4fcb25fe071db7e67eb059568ce552d4ff2f9`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.46 | **102.99** | 93.4 / 103.5 / 111.2 | +100.0 MW | +100.0 MW |
| **QLD1** | 105.10 | **106.91** | 97.9 / 107.0 / 115.7 | +100.0 MW | +100.0 MW |
| **SA1** | 86.62 | **87.11** | 77.3 / 87.2 / 96.3 | +100.0 MW | +100.0 MW |
| **TAS1** | 89.24 | **88.14** | 83.6 / 88.0 / 93.5 | +100.0 MW | +100.0 MW |
| **VIC1** | 96.59 | **94.82** | 86.4 / 95.0 / 102.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `104`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$9,845.93` vs AEMO Baseline `A$-11,679.04` (**+21,524.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$9,088.07` vs AEMO Baseline `A$-12,904.22` (**+21,992.30**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$3,935.92` (`448.1 MWh`) vs AEMO Baseline `A$-464.76` (`628.7 MWh`) (**+4,400.68**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.12 | 5.77 | -29.0% |
| QLD1 | 6.62 | 5.49 | -17.2% |
| SA1 | 30.12 | 14.39 | -52.2% |
| TAS1 | 9.23 | 8.10 | -12.2% |
| VIC1 | 9.95 | 7.74 | -22.2% |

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
