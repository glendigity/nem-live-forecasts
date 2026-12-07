# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T17:20:00+11:00`
- **Published (Sydney):** `2026-12-07T17:17:10.059039+11:00` (**`+-130s`** before interval start)
- **SHA-256 Digest:** `de65a16c61c40e526b30c020cfb8b82229d4312ac64df28cf70540ab3ec63f1d`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1720.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 152.85 | **143.77** | 118.6 / 145.3 / 163.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.87 | **135.67** | 118.1 / 135.2 / 154.7 | +0.0 MW | +0.0 MW |
| **SA1** | -130.08 | **-111.98** | -128.2 / -113.6 / -89.9 | -100.0 MW | -100.0 MW |
| **TAS1** | -62.93 | **-46.84** | -65.2 / -51.1 / -16.5 | +0.0 MW | -100.0 MW |
| **VIC1** | -60.00 | **-56.15** | -60.7 / -56.6 / -50.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 17:11 AEDT`
- **Settled pre-outcome intervals:** `135`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$47,038.66` vs AEMO Baseline `A$49,566.58` (**-2,527.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$45,870.49` vs AEMO Baseline `A$48,230.15` (**-2,359.66**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$44,438.50` (`772.0 MWh`) vs AEMO Baseline `A$57,123.29` (`757.7 MWh`) (**-12,684.80**)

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
