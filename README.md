# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T13:35:00+11:00`
- **Published (Sydney):** `2026-12-12T13:27:34.916000+11:00` (**`+146s`** before interval start)
- **SHA-256 Digest:** `75fab99fa009fdb0a9f233ed3e349e8c8407f5ebcf66ace8f1ae06ce3b36986a`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 60.99 | **66.63** | 57.1 / 66.3 / 77.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 82.89 | **81.42** | 70.0 / 81.7 / 92.0 | +0.0 MW | +0.0 MW |
| **SA1** | 10.01 | **10.63** | 3.3 / 10.8 / 17.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -13.65 | **-12.31** | -17.7 / -12.7 / -5.2 | -100.0 MW | -100.0 MW |
| **VIC1** | -13.45 | **-12.19** | -20.9 / -11.9 / -4.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1151` (`v3`: 825 · `v4`: 326)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$414,649.57` vs AEMO Baseline `A$341,629.56` (**+73,020.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$405,455.15` vs AEMO Baseline `A$332,952.74` (**+72,502.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,130.40` vs AEMO Baseline `A$11,211.75` (**-1,081.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$419,198.49` (`345.7 MWh`) vs AEMO Baseline `A$340,272.90` (`295.8 MWh`) (**+78,925.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.28 | 11.46 | -13.7% |
| QLD1 | 14.16 | 10.97 | -22.5% |
| SA1 | 24.17 | 16.63 | -31.2% |
| TAS1 | 13.15 | 10.36 | -21.2% |
| VIC1 | 16.88 | 12.66 | -25.0% |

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
