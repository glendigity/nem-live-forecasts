# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T15:30:00+11:00`
- **Published (Sydney):** `2026-12-15T15:22:14.465964+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `cd2d1f3c8b87882a05b27e0216553835ac4f55f89b542544afdca36a7de28206`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1530.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **171.56** | 142.1 / 171.0 / 203.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 97.60 | **113.64** | 96.5 / 111.8 / 137.2 | +0.0 MW | -100.0 MW |
| **SA1** | 242.01 | **234.78** | 178.0 / 240.1 / 274.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.00** | -10.1 / -7.1 / -3.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.48 | **-6.61** | -10.6 / -6.7 / -2.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2008` (`v3`: 825 · `v4`: 1183)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,058,013.64` vs AEMO Baseline `A$916,711.23` (**+141,302.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,042,762.96` vs AEMO Baseline `A$901,269.86` (**+141,493.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,147.61` vs AEMO Baseline `A$28,083.70` (**-3,936.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,060,286.57` (`675.2 MWh`) vs AEMO Baseline `A$909,438.07` (`292.6 MWh`) (**+150,848.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.56 | 11.41 | -31.1% |
| QLD1 | 13.76 | 10.21 | -25.8% |
| SA1 | 49.99 | 42.23 | -15.5% |
| TAS1 | 14.78 | 12.12 | -18.0% |
| VIC1 | 16.81 | 13.24 | -21.3% |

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
