# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T13:45:00+11:00`
- **Published (Sydney):** `2026-12-07T13:42:08.219890+11:00` (**`+-128s`** before interval start)
- **SHA-256 Digest:** `63796d29efe30c006b83ac1795bafda9c987fe4c38ddf9fd922738b74e119449`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1345.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **123.88** | 90.7 / 124.1 / 156.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 88.00 | **81.03** | 56.9 / 83.9 / 95.3 | +0.0 MW | +0.0 MW |
| **SA1** | -100.00 | **-104.42** | -137.9 / -98.7 / -94.3 | +100.0 MW | +100.0 MW |
| **TAS1** | -14.84 | **-27.73** | -50.5 / -25.3 / -12.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -50.01 | **-50.09** | -58.5 / -49.1 / -45.5 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 13:34 AEDT`
- **Settled pre-outcome intervals:** `126`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$49,428.66` vs AEMO Baseline `A$49,353.82` (**+74.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$48,478.62` vs AEMO Baseline `A$48,225.72` (**+252.90**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$40,410.88` (`484.5 MWh`) vs AEMO Baseline `A$35,347.31` (`448.8 MWh`) (**+5,063.57**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.63 | 6.42 | -39.6% |
| QLD1 | 7.95 | 6.27 | -21.2% |
| SA1 | 52.11 | 14.22 | -72.7% |
| TAS1 | 12.93 | 6.35 | -50.8% |
| VIC1 | 12.66 | 4.87 | -61.5% |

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
