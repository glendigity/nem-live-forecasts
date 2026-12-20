# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T07:30:00+11:00`
- **Published (Sydney):** `2026-12-21T07:22:11.845355+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `bf9af28b5c53a7d94ac77e75dbd0aa47f6ea15cd3d468861d7372bcc7733eff6`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **55.73** | 46.0 / 55.3 / 67.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.30 | **44.94** | 35.5 / 44.6 / 55.3 | +0.0 MW | +0.0 MW |
| **SA1** | 47.75 | **36.61** | 12.0 / 37.5 / 58.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 53.40 | **55.78** | 44.9 / 55.5 / 67.1 | +0.0 MW | +100.0 MW |
| **VIC1** | 49.02 | **45.20** | 31.3 / 45.2 / 59.1 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3277` (`v3`: 825 · `v4`: 1516 · `v5`: 936)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,386,452.74` vs AEMO Baseline `A$1,125,178.24` (**+261,274.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,995.49` vs AEMO Baseline `A$1,101,835.69` (**+261,159.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,944.23` vs AEMO Baseline `A$42,719.97` (**-5,775.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,375,820.37` (`97.7 MWh`) vs AEMO Baseline `A$1,133,459.50` (`311.9 MWh`) (**+242,360.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.79 | 10.54 | -28.7% |
| QLD1 | 12.69 | 9.43 | -25.6% |
| SA1 | 34.70 | 29.18 | -15.9% |
| TAS1 | 14.89 | 11.60 | -22.1% |
| VIC1 | 15.88 | 12.22 | -23.1% |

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
