# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T06:15:00+11:00`
- **Published (Sydney):** `2026-12-10T06:07:13.416415+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `9f30974e8e391f8d1682beb5cb06092e9743a3e1e67a8401a6782dbc845d4c59`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0615.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 131.25 | **130.62** | 116.7 / 130.8 / 144.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 124.42 | **129.02** | 116.8 / 129.0 / 141.1 | +100.0 MW | +100.0 MW |
| **SA1** | 57.85 | **65.47** | 56.1 / 63.8 / 80.1 | +100.0 MW | +100.0 MW |
| **TAS1** | 14.54 | **15.73** | 12.6 / 15.3 / 20.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **17.48** | 10.8 / 15.8 / 29.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `504`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$152,854.47` vs AEMO Baseline `A$121,303.59` (**+31,550.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$149,118.61` vs AEMO Baseline `A$118,115.60` (**+31,003.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,754.17` vs AEMO Baseline `A$4,317.60` (**-563.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$150,093.16` (`683.2 MWh`) vs AEMO Baseline `A$124,175.93` (`702.4 MWh`) (**+25,917.22**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.33 | 9.55 | -7.5% |
| QLD1 | 10.02 | 7.89 | -21.3% |
| SA1 | 17.87 | 12.21 | -31.7% |
| TAS1 | 11.82 | 9.56 | -19.1% |
| VIC1 | 12.38 | 10.34 | -16.4% |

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
