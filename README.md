# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T10:30:00+11:00`
- **Published (Sydney):** `2026-12-12T10:22:47.881173+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `74c36bba683ca15fe3fcca310f87fa94a2ff9ee0b069c3304d3b3a8d991ee95c`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.30 | **72.54** | 63.4 / 72.3 / 82.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.88 | **77.83** | 68.5 / 78.1 / 86.5 | +0.0 MW | +0.0 MW |
| **SA1** | -4.32 | **-6.12** | -17.0 / -4.9 / 0.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -4.40 | **-2.21** | -6.3 / -3.0 / 5.1 | -100.0 MW | -100.0 MW |
| **VIC1** | -4.15 | **-0.83** | -6.8 / -1.1 / 6.3 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1123` (`v3`: 825 · `v4`: 298)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$421,272.55` vs AEMO Baseline `A$347,062.92` (**+74,209.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$412,283.96` vs AEMO Baseline `A$338,594.44` (**+73,689.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,026.86` vs AEMO Baseline `A$11,097.95` (**-1,071.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$418,791.00` (`184.4 MWh`) vs AEMO Baseline `A$338,196.87` (`103.7 MWh`) (**+80,594.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.41 | 11.59 | -13.5% |
| QLD1 | 14.39 | 11.11 | -22.8% |
| SA1 | 24.71 | 17.00 | -31.2% |
| TAS1 | 13.31 | 10.52 | -20.9% |
| VIC1 | 17.14 | 12.89 | -24.8% |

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
