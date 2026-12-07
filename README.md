# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T19:10:00+11:00`
- **Published (Sydney):** `2026-12-07T19:02:12.715991+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `a6d77a630a76fb5a984be2ddbdc2657fde7cc1db7c4e6bae0327df5a7423f46c`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 146.89 | **148.22** | 135.7 / 148.5 / 159.9 | +100.0 MW | +0.0 MW |
| **QLD1** | 160.45 | **171.88** | 156.5 / 171.0 / 190.7 | +100.0 MW | -100.0 MW |
| **SA1** | 39.96 | **36.34** | 9.4 / 37.3 / 61.6 | -100.0 MW | -100.0 MW |
| **TAS1** | 18.69 | **17.18** | -2.8 / 16.6 / 39.5 | -100.0 MW | -100.0 MW |
| **VIC1** | -8.38 | **3.18** | -6.4 / -1.6 / 29.1 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-07 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `0`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$0.00` vs AEMO Baseline `A$0.00` (**+0.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$0.00` vs AEMO Baseline `A$0.00` (**+0.00**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$0.00` (`505.0 MWh`) vs AEMO Baseline `A$0.00` (`530.7 MWh`) (**+0.00**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `143`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | — | — | — |
| QLD1 | — | — | — |
| SA1 | — | — | — |
| TAS1 | — | — | — |
| VIC1 | — | — | — |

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
