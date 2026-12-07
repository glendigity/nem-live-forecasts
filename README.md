# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T13:50:00+11:00`
- **Published (Sydney):** `2026-12-07T13:47:07.285497+11:00` (**`+-127s`** before interval start)
- **SHA-256 Digest:** `4160e3763e594e152fc39b226741154cdb8a650b4f61f2a448efbb67478830a8`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.88 | **125.73** | 85.2 / 124.1 / 173.0 | +0.0 MW | -100.0 MW |
| **QLD1** | 93.09 | **88.17** | 65.1 / 91.1 / 101.1 | +0.0 MW | +0.0 MW |
| **SA1** | -101.02 | **-106.78** | -148.0 / -99.5 / -95.0 | +100.0 MW | +65.0 MW |
| **TAS1** | -13.84 | **-29.80** | -57.8 / -27.2 / -9.5 | +0.0 MW | -11.8 MW |
| **VIC1** | -59.06 | **-57.43** | -64.4 / -56.9 / -52.4 | -100.0 MW | -100.0 MW |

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
