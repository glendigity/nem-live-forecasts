# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T08:10:00+11:00`
- **Published (Sydney):** `2026-12-11T08:02:33.174120+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `6a022c3d7f8a4c023508a0de709de016173358d1bfcfd03228de000f838f6d0a`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.47 | **63.26** | 46.7 / 63.7 / 79.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 62.61 | **57.04** | 40.9 / 57.4 / 72.2 | +0.0 MW | +0.0 MW |
| **SA1** | -5.17 | **95.62** | -5.0 / 69.9 / 264.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 10.12 | **20.95** | 4.4 / 15.6 / 55.1 | +0.0 MW | -100.0 MW |
| **VIC1** | -13.45 | **-5.88** | -19.2 / -7.4 / 12.5 | +0.0 MW | -100.0 MW |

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
