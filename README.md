# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T18:05:00+11:00`
- **Published (Sydney):** `2026-12-17T17:57:18.207862+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `719dce84f05fc9af441af7ddd6e47c1fbfd032fad416f755577a139952a19e0d`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1805.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 112.75 | **142.44** | 115.3 / 140.2 / 176.3 | +0.0 MW | -100.0 MW |
| **QLD1** | 160.45 | **166.82** | 141.0 / 164.7 / 200.2 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-18.18** | -25.7 / -17.9 / -11.5 | -100.0 MW | -100.0 MW |
| **TAS1** | -6.46 | **-5.98** | -9.4 / -6.1 / -2.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.07 | **-6.11** | -11.5 / -5.8 / -1.8 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2288` (`v3`: 825 · `v4`: 1463)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,132,081.40` vs AEMO Baseline `A$918,090.81` (**+213,990.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,115,169.69` vs AEMO Baseline `A$900,853.90` (**+214,315.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,753.70` vs AEMO Baseline `A$33,526.36` (**-4,772.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,128,729.25` (`439.1 MWh`) vs AEMO Baseline `A$929,947.55` (`497.8 MWh`) (**+198,781.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.78 | 11.52 | -31.4% |
| QLD1 | 14.82 | 10.78 | -27.3% |
| SA1 | 45.46 | 38.34 | -15.7% |
| TAS1 | 15.89 | 12.33 | -22.4% |
| VIC1 | 16.03 | 12.90 | -19.6% |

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
