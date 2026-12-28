# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T05:40:00+11:00`
- **Published (Sydney):** `2026-12-29T05:32:11.354394+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `ebdf50b97c433d09229c625d89ed798a31f3d8fd2dce5dd2f5f0fc144bd5cffa`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.18 | **119.97** | 110.1 / 120.4 / 128.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 124.83 | **124.62** | 114.5 / 124.4 / 135.1 | +0.0 MW | +0.0 MW |
| **SA1** | 48.08 | **42.31** | 32.5 / 42.8 / 50.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.10 | **31.89** | 16.2 / 32.8 / 45.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **1.16** | -2.7 / 0.8 / 6.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5446` (`v3`: 825 · `v4`: 1516 · `v5`: 3105)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,496.50` vs AEMO Baseline `A$1,814,064.92` (**+376,431.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,586.42` vs AEMO Baseline `A$1,776,619.60` (**+373,966.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,233.25` vs AEMO Baseline `A$59,544.54` (**-7,311.29**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,174,290.67` (`81.8 MWh`) vs AEMO Baseline `A$1,812,840.24` (`118.7 MWh`) (**+361,450.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.28 | 9.32 | -24.1% |
| QLD1 | 10.48 | 7.92 | -24.4% |
| SA1 | 27.86 | 22.48 | -19.3% |
| TAS1 | 18.54 | 12.93 | -30.3% |
| VIC1 | 22.11 | 15.93 | -27.9% |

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
