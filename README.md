# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T09:35:00+11:00`
- **Published (Sydney):** `2026-12-08T09:27:12.110063+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `cd8fbc077f433a2055be2f28b0ae6c7609af84694ee940d337d4080bbcdd59cb`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 37.38 | **39.83** | 28.0 / 39.5 / 52.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 26.75 | **27.52** | 23.1 / 27.4 / 32.5 | +0.0 MW | +0.0 MW |
| **SA1** | -18.79 | **-14.22** | -23.9 / -14.6 / -3.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 72.12 | **18.01** | 1.7 / 16.5 / 40.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.00 | **6.30** | -3.1 / 5.5 / 18.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `4`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$4,100.18` vs AEMO Baseline `A$4,194.38` (**-94.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$3,964.11` vs AEMO Baseline `A$4,055.56` (**-91.45**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$-1,500.54` (`385.7 MWh`) vs AEMO Baseline `A$-1,523.59` (`383.5 MWh`) (**+23.05**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 4.45 | 6.72 | +51.1% |
| QLD1 | 12.69 | 8.38 | -34.0% |
| SA1 | 16.15 | 6.79 | -57.9% |
| TAS1 | 4.67 | 2.81 | -39.9% |
| VIC1 | 4.50 | 3.25 | -27.8% |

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
