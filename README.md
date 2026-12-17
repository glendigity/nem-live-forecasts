# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T13:15:00+11:00`
- **Published (Sydney):** `2026-12-17T13:07:35.060290+11:00` (**`+145s`** before interval start)
- **SHA-256 Digest:** `d24dc42700c103af7a62d6dafde8796af44882cc0403597bada1b936c4663035`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.07 | **83.28** | 64.2 / 82.3 / 105.3 | +0.0 MW | -100.0 MW |
| **QLD1** | 58.09 | **82.77** | 60.7 / 81.1 / 110.1 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-7.76** | -16.8 / -6.7 / -2.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-0.85** | -16.8 / -3.9 / 26.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-20.24** | -30.4 / -19.1 / -14.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2235` (`v3`: 825 · `v4`: 1410)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,140,576.83` vs AEMO Baseline `A$936,242.71` (**+204,334.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,123,945.24` vs AEMO Baseline `A$919,248.94` (**+204,696.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,371.51` vs AEMO Baseline `A$33,133.12` (**-4,761.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,132,053.01` (`226.0 MWh`) vs AEMO Baseline `A$933,672.28` (`290.4 MWh`) (**+198,380.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.22 | 11.20 | -31.0% |
| QLD1 | 13.95 | 10.26 | -26.4% |
| SA1 | 46.53 | 39.23 | -15.7% |
| TAS1 | 14.81 | 12.30 | -17.0% |
| VIC1 | 16.31 | 13.10 | -19.7% |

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
