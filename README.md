# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T20:00:00+11:00`
- **Published (Sydney):** `2026-12-12T19:52:18.978424+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `12daf28e942eabde666f90d89ccc3b7675d0f1b7d2b8b3e7335d828ff9c56068`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-2000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 294.90 | **294.28** | 266.4 / 294.1 / 323.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 254.10 | **278.71** | 254.2 / 276.2 / 310.4 | +100.0 MW | +0.0 MW |
| **SA1** | 400.00 | **528.93** | 413.5 / 502.9 / 718.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 326.23 | **344.11** | 305.1 / 341.2 / 392.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 372.33 | **436.61** | 367.4 / 424.0 / 541.8 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1227` (`v3`: 825 · `v4`: 402)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$445,331.40` vs AEMO Baseline `A$363,724.41` (**+81,607.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$435,320.59` vs AEMO Baseline `A$354,203.84` (**+81,116.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$11,366.85` vs AEMO Baseline `A$12,486.19` (**-1,119.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$471,433.59` (`604.3 MWh`) vs AEMO Baseline `A$357,380.08` (`467.5 MWh`) (**+114,053.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.34 | 11.36 | -14.9% |
| QLD1 | 14.57 | 10.93 | -25.0% |
| SA1 | 27.94 | 20.22 | -27.6% |
| TAS1 | 13.90 | 11.54 | -17.0% |
| VIC1 | 17.95 | 14.11 | -21.4% |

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
