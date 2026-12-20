# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T02:55:00+11:00`
- **Published (Sydney):** `2026-12-21T02:47:10.850295+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `4aee207739f5d9a420cc073cde8e293b1bd2e65fb3c3c34e30f371abe379fe11`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.77 | **89.86** | 80.8 / 90.2 / 98.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.57 | **79.13** | 72.4 / 79.1 / 85.8 | +0.0 MW | +0.0 MW |
| **SA1** | 91.76 | **92.36** | 82.5 / 92.0 / 103.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.76 | **86.99** | 79.5 / 87.4 / 92.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 90.40 | **88.43** | 80.3 / 88.5 / 96.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3224` (`v3`: 825 · `v4`: 1516 · `v5`: 883)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,360,507.86` vs AEMO Baseline `A$1,103,773.64` (**+256,734.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,337,395.61` vs AEMO Baseline `A$1,080,706.09` (**+256,689.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,415.96` vs AEMO Baseline `A$42,071.88` (**-5,655.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,368,062.84` (`438.4 MWh`) vs AEMO Baseline `A$1,130,547.63` (`593.5 MWh`) (**+237,515.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.92 | 10.65 | -28.6% |
| QLD1 | 12.82 | 9.53 | -25.6% |
| SA1 | 35.15 | 29.57 | -15.9% |
| TAS1 | 15.04 | 11.74 | -22.0% |
| VIC1 | 16.04 | 12.36 | -22.9% |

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
