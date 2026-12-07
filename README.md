# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T15:30:00+11:00`
- **Published (Sydney):** `2026-12-07T15:27:07.657782+11:00` (**`+-127s`** before interval start)
- **SHA-256 Digest:** `6e098c1a6206a4917fb896dcb7282f98ac0f91fb051c7ca3763ad1e499159a29`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1530.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **117.19** | 92.7 / 118.3 / 138.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.73 | **102.01** | 89.7 / 102.7 / 111.9 | -100.0 MW | +0.0 MW |
| **SA1** | -319.65 | **-291.31** | -327.3 / -300.4 / -227.5 | +100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **-9.24** | -14.3 / -8.9 / -5.5 | -100.0 MW | +0.0 MW |
| **VIC1** | -60.00 | **-56.36** | -62.2 / -56.2 / -51.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 15:04 AEDT`
- **Settled pre-outcome intervals:** `129`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$53,599.83` vs AEMO Baseline `A$51,257.46` (**+2,342.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$52,608.12` vs AEMO Baseline `A$50,071.03` (**+2,537.10**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$38,801.71` (`529.3 MWh`) vs AEMO Baseline `A$37,701.22` (`505.8 MWh`) (**+1,100.49**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.65 | 6.45 | -39.5% |
| QLD1 | 7.87 | 6.21 | -21.1% |
| SA1 | 51.34 | 15.15 | -70.5% |
| TAS1 | 13.46 | 6.73 | -50.0% |
| VIC1 | 12.49 | 4.89 | -60.9% |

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
