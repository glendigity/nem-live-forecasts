# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T14:10:00+11:00`
- **Published (Sydney):** `2026-12-07T14:07:08.421054+11:00` (**`+-128s`** before interval start)
- **SHA-256 Digest:** `bbdef183dfac6469c56eb800c0172d6e0c7b7c61eaf444c9c26225c7f54b27b7`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 107.94 | **119.91** | 85.3 / 117.5 / 163.2 | +100.0 MW | +0.0 MW |
| **QLD1** | 84.25 | **80.43** | 58.8 / 82.2 / 95.5 | +0.0 MW | +0.0 MW |
| **SA1** | -198.00 | **-187.60** | -220.9 / -188.1 / -155.2 | -100.0 MW | -64.7 MW |
| **TAS1** | -7.31 | **-12.71** | -24.5 / -11.7 / -4.1 | -0.0 MW | +0.0 MW |
| **VIC1** | -40.70 | **-34.13** | -54.4 / -32.7 / -18.9 | +55.0 MW | +100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 14:04 AEDT`
- **Settled pre-outcome intervals:** `128`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$49,576.24` vs AEMO Baseline `A$47,233.87` (**+2,342.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$48,609.53` vs AEMO Baseline `A$46,072.44` (**+2,537.10**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$41,466.99` (`480.4 MWh`) vs AEMO Baseline `A$37,094.28` (`462.8 MWh`) (**+4,372.71**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.63 | 6.41 | -39.7% |
| QLD1 | 7.83 | 6.21 | -20.7% |
| SA1 | 51.50 | 14.87 | -71.1% |
| TAS1 | 13.26 | 6.61 | -50.1% |
| VIC1 | 12.47 | 4.84 | -61.2% |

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
