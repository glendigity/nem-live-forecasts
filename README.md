# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T04:05:00+11:00`
- **Published (Sydney):** `2026-12-15T03:57:18.644829+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `7e89fce20cc78381d20a2cac527c03fa141f27be866f2f86cc8645e49bee9965`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0405.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.82 | **139.13** | 129.6 / 139.0 / 149.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 107.99 | **112.38** | 105.1 / 112.2 / 120.3 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **128.44** | 118.6 / 127.4 / 141.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 106.56 | **110.44** | 103.7 / 109.9 / 119.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 117.91 | **120.80** | 112.7 / 120.6 / 129.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1878` (`v3`: 825 · `v4`: 1053)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$629,345.18` vs AEMO Baseline `A$468,568.59` (**+160,776.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$615,280.70` vs AEMO Baseline `A$454,304.30` (**+160,976.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,996.62` vs AEMO Baseline `A$23,818.81` (**-1,822.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$646,753.44` (`569.5 MWh`) vs AEMO Baseline `A$483,621.46` (`549.3 MWh`) (**+163,131.98**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.30 | 11.80 | -31.8% |
| QLD1 | 14.41 | 10.62 | -26.3% |
| SA1 | 26.25 | 18.51 | -29.5% |
| TAS1 | 14.42 | 11.72 | -18.7% |
| VIC1 | 16.48 | 12.95 | -21.4% |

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
