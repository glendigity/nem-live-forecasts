# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T09:55:00+11:00`
- **Published (Sydney):** `2026-12-08T09:47:09.591621+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `466673587f5d880260a8e1c8d505482fe415a6978ea6ad6e363538b87b8bd44e`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0955.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 28.25 | **34.05** | 22.1 / 33.4 / 48.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 24.81 | **25.64** | 21.2 / 25.4 / 30.8 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-5.79** | -13.9 / -5.3 / 0.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **20.99** | -5.5 / 15.7 / 65.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **2.88** | -12.1 / 2.2 / 20.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-08 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `9`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$6,660.00` vs AEMO Baseline `A$4,767.18` (**+1,892.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$6,405.11` vs AEMO Baseline `A$4,500.70` (**+1,904.41**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$1,979.75` (`296.6 MWh`) vs AEMO Baseline `A$1,134.77` (`357.0 MWh`) (**+844.98**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.03 | 11.11 | +23.0% |
| QLD1 | 11.75 | 7.65 | -34.9% |
| SA1 | 10.50 | 6.01 | -42.8% |
| TAS1 | 15.87 | 5.44 | -65.7% |
| VIC1 | 8.18 | 5.72 | -30.0% |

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
