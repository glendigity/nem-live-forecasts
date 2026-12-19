# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T20:05:00+11:00`
- **Published (Sydney):** `2026-12-19T19:57:16.996742+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `e9b34394d1c8a4333b0836d328387cee58d0e82078167f0b07b1f8f81751f7b1`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-2005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.10 | **89.33** | 80.5 / 90.0 / 96.4 | +100.0 MW | +0.0 MW |
| **QLD1** | 84.25 | **85.36** | 78.6 / 85.4 / 92.0 | +0.0 MW | +0.0 MW |
| **SA1** | 65.49 | **66.28** | 56.7 / 66.5 / 74.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 58.10 | **61.24** | 51.2 / 61.2 / 71.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 33.33 | **51.56** | 35.5 / 51.3 / 67.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2865` (`v3`: 825 · `v4`: 1516 · `v5`: 524)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,264,228.46` vs AEMO Baseline `A$1,035,491.37` (**+228,737.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,243,484.40` vs AEMO Baseline `A$1,014,384.64` (**+229,099.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,860.83` vs AEMO Baseline `A$37,816.55` (**-4,955.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,293,708.27` (`811.0 MWh`) vs AEMO Baseline `A$1,076,078.30` (`892.6 MWh`) (**+217,629.98**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.85 | 11.24 | -29.1% |
| QLD1 | 13.78 | 10.17 | -26.2% |
| SA1 | 38.41 | 32.42 | -15.6% |
| TAS1 | 14.94 | 11.91 | -20.3% |
| VIC1 | 15.22 | 12.51 | -17.9% |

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
