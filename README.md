# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T00:50:00+11:00`
- **Published (Sydney):** `2026-12-09T00:42:12.326901+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `694c7179bcec0018b59a387ebc5d9012028ece250aca08df0e5b67ef50e4045a`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.44 | **102.25** | 93.5 / 102.3 / 110.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 92.30 | **94.41** | 87.3 / 94.1 / 102.3 | +0.0 MW | +0.0 MW |
| **SA1** | 94.43 | **95.44** | 85.7 / 94.9 / 106.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.20 | **74.22** | 69.8 / 74.3 / 78.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.69 | **94.40** | 84.7 / 94.3 / 104.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `155`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$28,993.71` vs AEMO Baseline `A$27,172.25` (**+1,821.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$27,648.40` vs AEMO Baseline `A$25,903.67` (**+1,744.73**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$1,787.70` vs AEMO Baseline `A$2,008.40` (**-220.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$73,331.07` (`967.5 MWh`) vs AEMO Baseline `A$54,105.08` (`779.2 MWh`) (**+19,225.99**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.93 | 8.51 | -14.3% |
| QLD1 | 8.34 | 6.62 | -20.7% |
| SA1 | 9.17 | 5.72 | -37.6% |
| TAS1 | 23.21 | 14.42 | -37.9% |
| VIC1 | 21.52 | 13.35 | -38.0% |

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
