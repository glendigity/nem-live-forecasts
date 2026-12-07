# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T09:40:00+11:00`
- **Published (Sydney):** `2026-12-08T09:32:10.624020+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `c5f7fd4442c820d092d8640f272e57996b2030667b29346b9ce425b415c792a7`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0940.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.51 | **43.02** | 24.5 / 43.3 / 61.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 27.00 | **27.15** | 22.3 / 27.0 / 32.6 | +0.0 MW | +0.0 MW |
| **SA1** | -40.37 | **-13.87** | -50.0 / -11.3 / 15.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **25.30** | 2.0 / 21.2 / 63.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 35.94 | **18.21** | 0.9 / 18.1 / 36.6 | +0.0 MW | +100.0 MW |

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
