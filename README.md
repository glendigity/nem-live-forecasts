# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T06:45:00+11:00`
- **Published (Sydney):** `2026-12-07T06:37:11.660492+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `31f188251325a0a932d877329061420b4d5a6b8407b26e0765d44ac9a16f3ca4`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-0645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 130.00 | **96.75** | 75.2 / 99.4 / 111.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 117.86 | **96.43** | 75.9 / 99.1 / 110.4 | +0.0 MW | +100.0 MW |
| **SA1** | 99.09 | **58.31** | 27.6 / 58.4 / 89.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 1.16 | **1.87** | 0.4 / 1.7 / 4.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **5.33** | -3.3 / 5.6 / 13.4 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 06:38 AEDT`
- **Settled pre-outcome intervals:** `97`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$56,183.16` vs AEMO Baseline `A$51,156.82` (**+5,026.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$55,529.41` vs AEMO Baseline `A$50,313.86` (**+5,215.55**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$25,387.86` (`87.2 MWh`) vs AEMO Baseline `A$20,441.00` (`108.5 MWh`) (**+4,946.86**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.77 | 5.40 | -44.7% |
| QLD1 | 7.34 | 5.24 | -28.6% |
| SA1 | 56.07 | 14.25 | -74.6% |
| TAS1 | 13.51 | 5.23 | -61.3% |
| VIC1 | 14.69 | 5.11 | -65.2% |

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
