# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T03:50:00+11:00`
- **Published (Sydney):** `2026-12-12T03:43:28.738870+11:00` (**`+92s`** before interval start)
- **SHA-256 Digest:** `80b3c934da310d5d81ecdc1670523e5cfa32ae29d677836aa45c9d033c954752`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 165.73 | **163.12** | 152.3 / 163.0 / 174.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 164.31 | **171.22** | 160.5 / 170.6 / 183.6 | +0.0 MW | +0.0 MW |
| **SA1** | 147.03 | **153.30** | 141.5 / 152.7 / 166.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 120.19 | **120.62** | 112.9 / 120.7 / 128.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 130.50 | **130.21** | 119.8 / 130.5 / 139.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1047` (`v3`: 825 · `v4`: 222)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$419,452.36` vs AEMO Baseline `A$315,102.53` (**+104,349.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$410,934.64` vs AEMO Baseline `A$306,940.21` (**+103,994.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,384.19` vs AEMO Baseline `A$10,352.72` (**-968.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$360,026.65` (`109.9 MWh`) vs AEMO Baseline `A$287,651.90` (`302.1 MWh`) (**+72,374.75**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.51 | 11.88 | -12.0% |
| QLD1 | 14.33 | 11.24 | -21.6% |
| SA1 | 24.99 | 16.84 | -32.6% |
| TAS1 | 13.60 | 10.65 | -21.6% |
| VIC1 | 17.58 | 13.19 | -25.0% |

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
