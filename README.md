# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T15:45:00+11:00`
- **Published (Sydney):** `2026-12-11T15:37:55.336859+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `d203818821f5dc12d790dddb5e4f6bce0f92e6dcce98f246395b7c3c2ab8e412`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-1545.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 43.97 | **54.80** | 43.2 / 53.7 / 70.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.22 | **58.91** | 44.6 / 56.4 / 81.8 | +0.0 MW | -100.0 MW |
| **SA1** | 30.01 | **28.70** | 7.0 / 30.1 / 45.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-34.91** | -63.5 / -32.2 / -12.9 | -100.0 MW | +0.0 MW |
| **VIC1** | -245.31 | **-230.73** | -273.3 / -237.2 / -165.6 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v4`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v4`):** `81`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$10,219.17` vs AEMO Baseline `A$16,312.38` (**-6,093.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$9,406.44` vs AEMO Baseline `A$15,363.10` (**-5,956.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,431.03` vs AEMO Baseline `A$1,420.39` (**+10.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$18,159.76` (`638.5 MWh`) vs AEMO Baseline `A$18,218.80` (`607.4 MWh`) (**-59.03**)
- **Archived prior-schema (`v1`/`v2`/`v3`) intervals (not pooled above):** `1109`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 6.51 | 6.34 | -2.6% |
| QLD1 | 9.66 | 8.00 | -17.1% |
| SA1 | 7.54 | 7.84 | +3.9% |
| TAS1 | 19.72 | 11.83 | -40.0% |
| VIC1 | 40.54 | 19.73 | -51.3% |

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
