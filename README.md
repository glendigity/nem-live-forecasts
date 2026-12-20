# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T00:40:00+11:00`
- **Published (Sydney):** `2026-12-21T00:32:11.115124+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `e2d6b20e1d13b787985137c75589058bbc1ad13057b7b985e35d41dc412b2604`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.85 | **88.15** | 80.4 / 88.5 / 95.1 | +100.0 MW | +0.0 MW |
| **QLD1** | 79.18 | **80.01** | 73.7 / 80.0 / 86.4 | +0.0 MW | +0.0 MW |
| **SA1** | 87.95 | **89.27** | 79.9 / 88.8 / 100.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 88.41 | **86.59** | 80.6 / 86.8 / 91.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 90.33 | **90.30** | 82.3 / 90.0 / 99.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3200` (`v3`: 825 · `v4`: 1516 · `v5`: 859)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,357,228.44` vs AEMO Baseline `A$1,103,773.64` (**+253,454.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,334,156.60` vs AEMO Baseline `A$1,080,706.09` (**+253,450.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,269.23` vs AEMO Baseline `A$41,871.42` (**-5,602.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,387.78` (`482.3 MWh`) vs AEMO Baseline `A$1,130,022.05` (`593.5 MWh`) (**+237,365.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.98 | 10.69 | -28.6% |
| QLD1 | 12.88 | 9.58 | -25.7% |
| SA1 | 35.36 | 29.75 | -15.9% |
| TAS1 | 15.13 | 11.80 | -22.0% |
| VIC1 | 16.12 | 12.42 | -23.0% |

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
