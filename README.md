# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T09:00:00+11:00`
- **Published (Sydney):** `2026-12-07T08:57:09.448373+11:00` (**`+-129s`** before interval start)
- **SHA-256 Digest:** `5abf65e5ca7270fe4cc32d01c0dd297dd89841b7675fcbaf7885d776b422a32b`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0900.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.24 | **75.97** | 54.5 / 72.8 / 108.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 42.31 | **39.27** | 26.7 / 40.3 / 48.5 | -100.0 MW | -100.0 MW |
| **SA1** | -20.00 | **-17.23** | -22.2 / -17.3 / -12.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-6.81** | -8.4 / -7.1 / -3.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -18.76 | **-17.00** | -20.6 / -17.0 / -13.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 08:34 AEDT`
- **Settled pre-outcome intervals:** `118`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$49,712.87` vs AEMO Baseline `A$53,515.20` (**-3,802.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$48,869.91` vs AEMO Baseline `A$52,520.70` (**-3,650.79**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$42,458.86` (`238.4 MWh`) vs AEMO Baseline `A$41,759.07` (`177.2 MWh`) (**+699.78**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.46 | 6.24 | -40.3% |
| QLD1 | 8.02 | 6.23 | -22.3% |
| SA1 | 54.12 | 14.35 | -73.5% |
| TAS1 | 12.14 | 5.42 | -55.4% |
| VIC1 | 12.83 | 4.71 | -63.3% |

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
