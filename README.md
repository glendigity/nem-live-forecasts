# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T16:50:00+11:00`
- **Published (Sydney):** `2026-12-07T16:47:10.987121+11:00` (**`+-130s`** before interval start)
- **SHA-256 Digest:** `9443fecb6011489dba504e6a0616b42cc647722e6a68b536bacb1cd223689e0c`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1650.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 116.06 | **118.65** | 99.4 / 118.9 / 137.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 100.00 | **113.02** | 96.7 / 111.1 / 136.4 | -100.0 MW | -3.2 MW |
| **SA1** | -101.02 | **-93.82** | -111.6 / -92.5 / -80.2 | -100.0 MW | +85.0 MW |
| **TAS1** | 2.69 | **-11.65** | -51.3 / -11.0 / 28.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -59.03 | **-56.34** | -59.9 / -56.7 / -51.3 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 16:34 AEDT`
- **Settled pre-outcome intervals:** `134`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$48,478.14` vs AEMO Baseline `A$47,712.34` (**+765.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$47,334.96` vs AEMO Baseline `A$46,400.91` (**+934.05**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$41,890.16` (`674.6 MWh`) vs AEMO Baseline `A$48,039.02` (`651.3 MWh`) (**-6,148.86**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.56 | 6.54 | -38.1% |
| QLD1 | 8.03 | 6.28 | -21.8% |
| SA1 | 50.55 | 15.89 | -68.6% |
| TAS1 | 14.23 | 7.38 | -48.2% |
| VIC1 | 12.53 | 5.23 | -58.3% |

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
