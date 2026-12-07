# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T08:15:00+11:00`
- **Published (Sydney):** `2026-12-08T08:07:12.716040+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `7093f89341349f6dd7604e312446a38abaf51f006aaa3ce759704253cad81994`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0815.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.06 | **47.95** | 30.5 / 47.1 / 68.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.31 | **39.51** | 24.5 / 40.8 / 50.3 | +0.0 MW | +0.0 MW |
| **SA1** | -7.73 | **-11.34** | -20.3 / -10.5 / -5.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 45.19 | **45.48** | 34.0 / 45.7 / 56.3 | +0.0 MW | +100.0 MW |
| **VIC1** | 44.33 | **40.56** | 23.0 / 41.2 / 55.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `133`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$46,224.34` vs AEMO Baseline `A$27,877.57` (**+18,346.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$45,010.62` vs AEMO Baseline `A$26,033.60` (**+18,977.02**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$25,749.29` (`9.0 MWh`) vs AEMO Baseline `A$8,059.01` (`68.2 MWh`) (**+17,690.28**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 8.85 | 5.70 | -35.6% |
| QLD1 | 7.00 | 5.59 | -20.1% |
| SA1 | 28.75 | 14.30 | -50.3% |
| TAS1 | 9.16 | 7.73 | -15.6% |
| VIC1 | 10.08 | 7.44 | -26.1% |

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
