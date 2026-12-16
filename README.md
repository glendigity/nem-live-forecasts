# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T05:50:00+11:00`
- **Published (Sydney):** `2026-12-17T05:42:11.063579+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `fae9432eea7e5c43fe119c74ef9dd259f258c0971c1ba7e95182128056449fdd`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0550.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.14 | **114.25** | 103.5 / 114.6 / 124.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 105.08 | **107.35** | 98.8 / 107.3 / 115.9 | +0.0 MW | +100.0 MW |
| **SA1** | 90.44 | **94.45** | 82.7 / 93.7 / 108.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 56.15 | **57.48** | 50.2 / 56.9 / 66.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **19.25** | 11.1 / 18.0 / 31.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2145` (`v3`: 825 · `v4`: 1320)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,113,257.06` vs AEMO Baseline `A$900,825.05` (**+212,432.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,097,236.53` vs AEMO Baseline `A$884,578.45` (**+212,658.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,285.10` vs AEMO Baseline `A$30,863.58` (**-4,578.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,116,762.41` (`454.0 MWh`) vs AEMO Baseline `A$927,062.37` (`673.4 MWh`) (**+189,700.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.15 | 11.19 | -30.7% |
| QLD1 | 13.67 | 10.06 | -26.4% |
| SA1 | 47.94 | 40.36 | -15.8% |
| TAS1 | 14.68 | 12.20 | -16.9% |
| VIC1 | 16.82 | 13.48 | -19.9% |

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
