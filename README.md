# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T17:40:00+11:00`
- **Published (Sydney):** `2026-12-07T17:37:08.477520+11:00` (**`+-128s`** before interval start)
- **SHA-256 Digest:** `4c52b5e795cb35c682a70608aed16fa030de43e42e1dce7a254c637fdb8b4e4c`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1740.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **148.08** | 124.5 / 148.2 / 171.0 | +0.0 MW | -100.0 MW |
| **QLD1** | 127.50 | **152.19** | 131.2 / 150.8 / 177.5 | +0.0 MW | +0.0 MW |
| **SA1** | -40.90 | **-30.16** | -42.6 / -29.6 / -19.5 | -0.0 MW | -100.0 MW |
| **TAS1** | 19.61 | **5.56** | -12.8 / 7.2 / 19.6 | -0.0 MW | +100.0 MW |
| **VIC1** | -24.03 | **-20.46** | -25.2 / -20.7 / -15.0 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 17:34 AEDT`
- **Settled pre-outcome intervals:** `135`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$47,038.66` vs AEMO Baseline `A$49,566.58` (**-2,527.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$45,870.49` vs AEMO Baseline `A$48,230.15` (**-2,359.66**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$46,293.88` (`800.9 MWh`) vs AEMO Baseline `A$58,119.93` (`828.2 MWh`) (**-11,826.04**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.48 | 6.51 | -37.9% |
| QLD1 | 8.04 | 6.29 | -21.7% |
| SA1 | 50.17 | 15.86 | -68.4% |
| TAS1 | 14.22 | 7.49 | -47.3% |
| VIC1 | 12.44 | 5.22 | -58.0% |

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
