# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T09:00:00+11:00`
- **Published (Sydney):** `2026-12-11T08:52:41.356548+11:00` (**`+139s`** before interval start)
- **SHA-256 Digest:** `79429b681b8580a6b9ba7d3dce8a30d8d195a3f068fd95ded9a2181902e07d15`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0900.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.81 | **58.39** | 47.6 / 58.4 / 69.6 | -100.0 MW | +0.0 MW |
| **QLD1** | 53.01 | **58.60** | 47.6 / 58.0 / 71.7 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **0.24** | -9.1 / -0.8 / 13.3 | +100.0 MW | +0.0 MW |
| **TAS1** | 0.11 | **1.57** | -2.6 / 0.8 / 8.9 | +0.0 MW | -100.0 MW |
| **VIC1** | -7.48 | **-5.79** | -11.7 / -6.0 / 0.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `822`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$286,475.00` vs AEMO Baseline `A$238,614.24` (**+47,860.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$280,137.45` vs AEMO Baseline `A$233,017.51` (**+47,119.94**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,550.84` vs AEMO Baseline `A$7,312.44` (**-761.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$261,882.08` (`39.6 MWh`) vs AEMO Baseline `A$220,280.22` (`150.4 MWh`) (**+41,601.86**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.78 | 11.47 | -10.3% |
| QLD1 | 12.93 | 10.47 | -19.1% |
| SA1 | 25.82 | 16.86 | -34.7% |
| TAS1 | 11.88 | 9.58 | -19.4% |
| VIC1 | 13.34 | 10.59 | -20.6% |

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
