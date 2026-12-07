# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T12:10:00+11:00`
- **Published (Sydney):** `2026-12-07T12:07:07.923943+11:00` (**`+-127s`** before interval start)
- **SHA-256 Digest:** `37c92f130be90acfcba2e6ab3a0d09a9da59e9a1295df4eb546d538e549d66ad`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.43 | **82.93** | 57.9 / 84.5 / 102.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.45 | **69.56** | 51.2 / 71.7 / 80.1 | +0.0 MW | +0.0 MW |
| **SA1** | -176.00 | **-174.64** | -192.9 / -174.6 / -155.6 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **-11.16** | -20.0 / -11.1 / -2.7 | -0.0 MW | +0.0 MW |
| **VIC1** | -25.13 | **-25.33** | -37.6 / -23.8 / -18.9 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 12:04 AEDT`
- **Settled pre-outcome intervals:** `121`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$50,186.24` vs AEMO Baseline `A$50,643.31` (**-457.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$49,293.28` vs AEMO Baseline `A$49,590.22` (**-296.93**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$43,557.84` (`475.5 MWh`) vs AEMO Baseline `A$38,386.20` (`445.6 MWh`) (**+5,171.64**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.61 | 6.34 | -40.3% |
| QLD1 | 8.11 | 6.30 | -22.4% |
| SA1 | 53.13 | 14.13 | -73.4% |
| TAS1 | 12.27 | 5.65 | -53.9% |
| VIC1 | 12.72 | 4.65 | -63.5% |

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
