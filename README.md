# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-10T04:10:00+11:00`
- **Published (Sydney):** `2026-12-10T04:02:07.688415+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `13cf027951a1ddc5d4afc67d723a962c4fa442640d6708de96490618dca93810`
- **DigiCert Timestamp Proof:** `receipts/20261210/seal-20261210-0410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 142.56 | **137.17** | 124.7 / 138.1 / 146.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.90 | **131.26** | 121.2 / 131.6 / 139.9 | +0.0 MW | +0.0 MW |
| **SA1** | 57.22 | **59.86** | 53.6 / 59.1 / 68.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.06 | **1.66** | -0.8 / 1.3 / 5.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **3.09** | -0.5 / 2.5 / 8.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-10 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `474`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$125,065.27` vs AEMO Baseline `A$104,434.61` (**+20,630.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$121,587.73` vs AEMO Baseline `A$101,421.63` (**+20,166.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,666.36` vs AEMO Baseline `A$4,232.29` (**-565.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$154,423.59` (`963.4 MWh`) vs AEMO Baseline `A$126,577.85` (`875.5 MWh`) (**+27,845.74**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.33 | 9.78 | -5.3% |
| QLD1 | 10.15 | 8.14 | -19.8% |
| SA1 | 18.63 | 12.78 | -31.4% |
| TAS1 | 12.52 | 10.04 | -19.8% |
| VIC1 | 13.11 | 10.72 | -18.2% |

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
