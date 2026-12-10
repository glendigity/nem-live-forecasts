# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T08:45:00+11:00`
- **Published (Sydney):** `2026-12-11T08:37:13.153799+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `4620e1f17067d42e9806a10b2f9e182d8a6d6d6c1afb16e163406ae025ba6f6f`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0845.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 63.95 | **63.87** | 51.8 / 64.1 / 75.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 62.60 | **62.21** | 51.9 / 62.1 / 73.1 | +0.0 MW | +0.0 MW |
| **SA1** | -5.17 | **0.81** | -7.2 / -0.8 / 14.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 9.71 | **10.70** | 5.8 / 9.3 / 20.8 | -100.0 MW | -100.0 MW |
| **VIC1** | 0.00 | **-1.10** | -6.9 / -1.1 / 4.6 | +0.0 MW | +0.0 MW |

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
