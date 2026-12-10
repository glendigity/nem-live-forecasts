# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T23:10:00+11:00`
- **Published (Sydney):** `2026-12-10T23:02:07.900970+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `62ec1cb49b0cedb6161de8510538150b22da5309994ea589d257d5b8a0d585cf`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-2310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 187.30 | **177.55** | 158.3 / 178.3 / 195.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 184.51 | **190.07** | 172.4 / 189.6 / 208.8 | +0.0 MW | +0.0 MW |
| **SA1** | 116.55 | **122.14** | 111.5 / 121.0 / 136.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.20 | **74.93** | 71.1 / 74.7 / 79.6 | +100.0 MW | +0.0 MW |
| **VIC1** | 81.00 | **85.14** | 77.2 / 84.1 / 96.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `708`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$202,182.97` vs AEMO Baseline `A$172,018.63` (**+30,164.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$196,735.68` vs AEMO Baseline `A$167,319.40` (**+29,416.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,073.57` vs AEMO Baseline `A$6,717.33` (**-643.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$235,627.91` (`787.8 MWh`) vs AEMO Baseline `A$202,641.35` (`739.3 MWh`) (**+32,986.56**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 11.17 | -3.7% |
| QLD1 | 11.93 | 9.95 | -16.6% |
| SA1 | 27.07 | 17.34 | -35.9% |
| TAS1 | 12.21 | 9.70 | -20.6% |
| VIC1 | 13.62 | 10.76 | -21.0% |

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
