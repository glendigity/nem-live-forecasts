# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-08T01:35:00+11:00`
- **Published (Sydney):** `2026-12-08T01:27:07.155315+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `735bd52e3a369ff0fc4c2c576e76da7c4420eb8235c12361795e1e0e2bf6a1ed`
- **DigiCert Timestamp Proof:** `receipts/20261208/seal-20261208-0135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.46 | **99.67** | 93.1 / 100.0 / 105.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 95.00 | **96.43** | 91.9 / 96.5 / 100.7 | +0.0 MW | +0.0 MW |
| **SA1** | 101.02 | **97.75** | 89.4 / 98.1 / 105.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 91.51 | **91.69** | 89.2 / 91.8 / 93.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 99.36 | **99.07** | 94.7 / 99.2 / 103.1 | -0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v2`, Strictly Pre-Outcome)

- **Last updated (Sydney):** `2026-12-08 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v2` (`input_parity_version=2`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v2`):** `50`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$11,401.99` vs AEMO Baseline `A$2,120.43` (**+9,281.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$10,895.58` vs AEMO Baseline `A$1,437.96` (**+9,457.62**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$11,999.14` (`506.4 MWh`) vs AEMO Baseline `A$11,683.90` (`606.0 MWh`) (**+315.24**)
- **Archived pre-fix (`v1`) intervals (not pooled above):** `144`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.02 | 6.22 | -31.0% |
| QLD1 | 7.35 | 6.03 | -17.9% |
| SA1 | 51.05 | 22.55 | -55.8% |
| TAS1 | 10.90 | 10.57 | -3.1% |
| VIC1 | 10.54 | 9.06 | -14.0% |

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
