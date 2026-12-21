# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T17:30:00+11:00`
- **Published (Sydney):** `2026-12-21T17:22:09.668431+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `8a54d0ab6cd7e5b792bdeb94660aee6f450a817d73e45ee4df4164a8384d207a`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.00 | **99.91** | 88.6 / 99.9 / 111.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.45 | **85.04** | 76.7 / 84.3 / 95.9 | +0.0 MW | +0.0 MW |
| **SA1** | 105.56 | **183.88** | 124.2 / 174.6 / 268.2 | +0.0 MW | -100.0 MW |
| **TAS1** | 217.05 | **162.29** | 114.0 / 163.0 / 209.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 245.33 | **212.91** | 150.4 / 207.3 / 292.6 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3394` (`v3`: 825 · `v4`: 1516 · `v5`: 1053)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,356,775.20` vs AEMO Baseline `A$1,094,985.45` (**+261,789.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,332,162.44` vs AEMO Baseline `A$1,070,528.53` (**+261,633.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,371.75` vs AEMO Baseline `A$44,186.90` (**-5,815.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,428,561.31` (`910.5 MWh`) vs AEMO Baseline `A$1,150,204.79` (`786.2 MWh`) (**+278,356.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.71 | 10.64 | -27.7% |
| QLD1 | 12.76 | 9.41 | -26.2% |
| SA1 | 34.59 | 28.65 | -17.2% |
| TAS1 | 14.94 | 11.57 | -22.6% |
| VIC1 | 15.86 | 12.18 | -23.2% |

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
