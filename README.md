# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T18:35:00+11:00`
- **Published (Sydney):** `2026-12-07T18:32:13.273477+11:00` (**`+-133s`** before interval start)
- **SHA-256 Digest:** `9cbf2538ea282da115c5fd8b794236f40dbce36f2c6109c3e382234f88fc5d43`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.10 | **144.96** | 131.5 / 146.2 / 154.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 158.72 | **173.94** | 158.7 / 172.3 / 194.1 | +0.0 MW | +0.0 MW |
| **SA1** | -15.46 | **-9.31** | -19.9 / -8.6 / -1.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-5.58** | -7.7 / -6.2 / -1.1 | -0.0 MW | +0.0 MW |
| **VIC1** | -59.47 | **-19.66** | -37.2 / -19.3 / -2.8 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 18:04 AEDT`
- **Settled pre-outcome intervals:** `139`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$46,792.59` vs AEMO Baseline `A$47,955.64` (**-1,163.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$45,588.99` vs AEMO Baseline `A$46,554.43` (**-965.44**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$47,674.32` (`786.9 MWh`) vs AEMO Baseline `A$62,377.67` (`806.8 MWh`) (**-14,703.35**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.32 | 6.46 | -37.4% |
| QLD1 | 8.40 | 6.19 | -26.2% |
| SA1 | 49.26 | 15.89 | -67.7% |
| TAS1 | 14.24 | 7.57 | -46.9% |
| VIC1 | 12.25 | 5.20 | -57.6% |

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
