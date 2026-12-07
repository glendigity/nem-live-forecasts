# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T18:40:00+11:00`
- **Published (Sydney):** `2026-12-07T18:37:08.915739+11:00` (**`+-128s`** before interval start)
- **SHA-256 Digest:** `ead2e0911ebc221fb9a1adf55248d01e8fcec26b566046b6fc190d3c352efd45`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.43 | **152.38** | 140.1 / 152.6 / 164.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 160.44 | **175.03** | 159.6 / 173.2 / 196.6 | +0.0 MW | +0.0 MW |
| **SA1** | -13.69 | **-12.58** | -22.0 / -11.8 / -6.0 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **-6.68** | -8.1 / -7.0 / -4.0 | -0.0 MW | +0.0 MW |
| **VIC1** | -59.47 | **-41.70** | -50.7 / -43.7 / -27.0 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 18:34 AEDT`
- **Settled pre-outcome intervals:** `142`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$47,634.47` vs AEMO Baseline `A$47,218.15` (**+416.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$46,400.04` vs AEMO Baseline `A$45,766.95` (**+633.09**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$48,015.73` (`761.1 MWh`) vs AEMO Baseline `A$62,991.48` (`760.2 MWh`) (**-14,975.75**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.26 | 6.44 | -37.2% |
| QLD1 | 8.79 | 6.31 | -28.2% |
| SA1 | 49.12 | 15.67 | -68.1% |
| TAS1 | 14.15 | 7.53 | -46.8% |
| VIC1 | 12.03 | 5.12 | -57.5% |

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
