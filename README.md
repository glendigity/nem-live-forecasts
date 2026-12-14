# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T15:40:00+11:00`
- **Published (Sydney):** `2026-12-14T15:33:15.598158+11:00` (**`+105s`** before interval start)
- **SHA-256 Digest:** `37b63ecc28f4315cf78f354ef30d56389372a5d655a9832688d52af1a95fa21e`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 701.71 | **314.80** | 137.3 / 286.6 / 624.7 | +100.0 MW | +100.0 MW |
| **QLD1** | 78.51 | **97.79** | 74.3 / 93.3 / 136.1 | -100.0 MW | -100.0 MW |
| **SA1** | 180.00 | **196.58** | 161.2 / 192.4 / 247.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.06 | **14.58** | -22.8 / 12.5 / 62.2 | +0.0 MW | +100.0 MW |
| **VIC1** | 15.64 | **11.28** | -3.4 / 11.1 / 26.4 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1739` (`v3`: 825 · `v4`: 914)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$623,802.12` vs AEMO Baseline `A$483,711.51` (**+140,090.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$610,270.26` vs AEMO Baseline `A$470,438.88` (**+139,831.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,416.09` vs AEMO Baseline `A$22,279.10` (**-1,863.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$615,202.20` (`563.4 MWh`) vs AEMO Baseline `A$475,022.43` (`454.4 MWh`) (**+140,179.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.36 | 11.32 | -21.2% |
| QLD1 | 14.47 | 10.83 | -25.2% |
| SA1 | 27.16 | 19.16 | -29.5% |
| TAS1 | 14.59 | 12.01 | -17.7% |
| VIC1 | 17.02 | 13.33 | -21.7% |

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
