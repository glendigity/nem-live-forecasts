# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T07:40:00+11:00`
- **Published (Sydney):** `2026-12-11T07:32:09.886035+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `bb54ac0032b6b3e48ad3b739658d0eaf12959d32d66eb578905d2cb206a2f206`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0740.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.21 | **66.97** | 51.7 / 67.5 / 80.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 67.85 | **66.35** | 51.0 / 66.4 / 81.5 | +0.0 MW | +0.0 MW |
| **SA1** | 78.06 | **76.41** | 38.9 / 74.7 / 118.5 | +0.0 MW | +100.0 MW |
| **TAS1** | 41.99 | **37.60** | 25.9 / 38.3 / 46.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 10.50 | **8.43** | -1.2 / 8.2 / 18.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `810`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$286,459.17` vs AEMO Baseline `A$233,747.73` (**+52,711.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$280,208.29` vs AEMO Baseline `A$228,331.83` (**+51,876.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,533.13` vs AEMO Baseline `A$7,239.47` (**-706.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$263,849.96` (`16.5 MWh`) vs AEMO Baseline `A$222,518.34` (`196.1 MWh`) (**+41,331.61**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.80 | 11.49 | -10.2% |
| QLD1 | 12.95 | 10.48 | -19.0% |
| SA1 | 25.35 | 16.39 | -35.3% |
| TAS1 | 11.87 | 9.54 | -19.7% |
| VIC1 | 13.39 | 10.61 | -20.8% |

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
