# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T16:25:00+11:00`
- **Published (Sydney):** `2026-12-07T16:22:11.812854+11:00` (**`+-131s`** before interval start)
- **SHA-256 Digest:** `7805e282c431a7abf07f8c97509a10476f8ca384560c2a21589615ada2a3d583`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.18 | **103.48** | 70.6 / 103.9 / 138.1 | +0.0 MW | -100.0 MW |
| **QLD1** | 68.26 | **91.78** | 64.2 / 93.7 / 116.1 | -100.0 MW | -100.0 MW |
| **SA1** | -100.00 | **-98.57** | -121.2 / -97.1 / -80.1 | -100.0 MW | +100.0 MW |
| **TAS1** | -7.31 | **-23.81** | -49.1 / -19.6 / -9.1 | +0.0 MW | -35.3 MW |
| **VIC1** | -59.03 | **-54.63** | -62.7 / -54.3 / -47.6 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 16:04 AEDT`
- **Settled pre-outcome intervals:** `133`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$49,777.25` vs AEMO Baseline `A$49,070.54` (**+706.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$48,660.54` vs AEMO Baseline `A$47,784.11` (**+876.43**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$38,870.30` (`630.9 MWh`) vs AEMO Baseline `A$42,061.08` (`578.1 MWh`) (**-3,190.77**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.60 | 6.55 | -38.2% |
| QLD1 | 7.98 | 6.31 | -20.9% |
| SA1 | 50.93 | 15.99 | -68.6% |
| TAS1 | 14.00 | 7.21 | -48.5% |
| VIC1 | 12.63 | 5.26 | -58.3% |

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
