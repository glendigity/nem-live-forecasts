# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T11:30:00+11:00`
- **Published (Sydney):** `2026-12-10T11:22:08.713024+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `b59d88d052412de194af896aa0a52909828674673dafe43eee3c00b328f6b255`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-1130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.51 | **56.31** | 48.4 / 56.2 / 64.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.58 | **59.18** | 52.5 / 58.2 / 69.3 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-5.17** | -11.7 / -4.8 / 0.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -3.74 | **-2.76** | -7.1 / -2.7 / 1.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -3.54 | **-1.55** | -8.0 / -1.5 / 4.5 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `564`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$176,989.96` vs AEMO Baseline `A$162,091.27` (**+14,898.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$172,786.57` vs AEMO Baseline `A$158,485.66` (**+14,300.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$4,076.71` vs AEMO Baseline `A$4,645.68` (**-568.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$167,844.06` (`343.3 MWh`) vs AEMO Baseline `A$154,300.98` (`366.4 MWh`) (**+13,543.08**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.21 | 9.49 | -7.0% |
| QLD1 | 9.79 | 7.82 | -20.1% |
| SA1 | 30.46 | 18.98 | -37.7% |
| TAS1 | 11.23 | 9.15 | -18.5% |
| VIC1 | 11.56 | 9.78 | -15.3% |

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
