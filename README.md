# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T18:20:00+11:00`
- **Published (Sydney):** `2026-12-07T18:12:11.122391+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `9b222d4538f0c6f623061d877fcc7dfb19afa22aee66dab5a1bd617af95fa9fd`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1820.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 133.70 | **143.63** | 128.0 / 143.0 / 161.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.87 | **150.17** | 134.7 / 147.8 / 173.0 | +0.0 MW | +0.0 MW |
| **SA1** | 64.49 | **-8.74** | -46.2 / -15.8 / 47.0 | +30.0 MW | +100.0 MW |
| **TAS1** | 19.69 | **7.30** | -10.1 / 8.8 / 21.5 | -0.0 MW | -0.0 MW |
| **VIC1** | -5.09 | **-7.63** | -21.6 / -5.6 / -0.9 | +100.0 MW | +100.0 MW |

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
