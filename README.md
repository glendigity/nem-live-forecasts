# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T12:25:00+11:00`
- **Published (Sydney):** `2026-12-07T12:22:07.838509+11:00` (**`+-127s`** before interval start)
- **SHA-256 Digest:** `d7e9884bee563f845c947cc6ee0d9219aa967b5530fbd251d02bbb5d9f464928`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.92 | **77.81** | 51.5 / 78.3 / 102.5 | -100.0 MW | -100.0 MW |
| **QLD1** | 60.72 | **65.89** | 45.1 / 67.6 / 81.0 | +0.0 MW | -100.0 MW |
| **SA1** | -176.00 | **-180.57** | -196.4 / -180.2 / -165.4 | +85.0 MW | +100.0 MW |
| **TAS1** | -7.31 | **-12.60** | -26.5 / -12.4 / 0.3 | -0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-33.64** | -46.1 / -33.1 / -23.4 | +0.0 MW | -82.4 MW |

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
