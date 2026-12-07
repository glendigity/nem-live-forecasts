# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T21:40:00+11:00`
- **Published (Sydney):** `2026-12-07T21:32:10.972863+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `b6f978f0a1cede0d2091004dd50d106f42057e3bfb201013084f99a87d2ae4bb`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-2140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.88 | **121.68** | 103.8 / 121.9 / 139.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 133.78 | **142.50** | 122.1 / 142.5 / 163.7 | +6.3 MW | +100.0 MW |
| **SA1** | 174.87 | **131.68** | 92.4 / 130.4 / 174.7 | +0.0 MW | +76.3 MW |
| **TAS1** | 107.76 | **101.26** | 83.9 / 103.0 / 114.0 | +100.0 MW | +100.0 MW |
| **VIC1** | 108.02 | **100.76** | 83.7 / 102.4 / 113.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-07 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `2`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$4,201.28` vs AEMO Baseline `A$-2,221.66` (**+6,422.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$4,117.95` vs AEMO Baseline `A$-2,279.99` (**+6,397.94**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$-9,667.89` (`492.8 MWh`) vs AEMO Baseline `A$-6,105.29` (`554.7 MWh`) (**-3,562.61**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 2.89 | 4.19 | +44.8% |
| QLD1 | 14.17 | 2.73 | -80.8% |
| SA1 | 130.36 | 120.32 | -7.7% |
| TAS1 | 26.50 | 24.55 | -7.3% |
| VIC1 | 4.26 | 12.05 | +183.2% |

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
