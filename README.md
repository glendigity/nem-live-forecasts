# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T21:05:00+11:00`
- **Published (Sydney):** `2026-12-22T20:57:31.890705+11:00` (**`+149s`** before interval start)
- **SHA-256 Digest:** `dd910f78c5f8b02a303d24577af33a907b850e3e3276a4c87a90d49391158119`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-2105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **128.59** | 117.9 / 128.9 / 138.4 | +100.0 MW | +100.0 MW |
| **QLD1** | 119.30 | **119.70** | 111.7 / 119.5 / 128.1 | +0.0 MW | +0.0 MW |
| **SA1** | 134.54 | **101.75** | 45.6 / 99.0 / 169.4 | +100.0 MW | +100.0 MW |
| **TAS1** | 0.02 | **84.44** | 33.7 / 84.1 / 132.0 | +100.0 MW | -100.0 MW |
| **VIC1** | 0.00 | **116.00** | 55.7 / 114.6 / 169.3 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3709` (`v3`: 825 · `v4`: 1516 · `v5`: 1368)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,760,485.08` vs AEMO Baseline `A$1,469,462.10` (**+291,022.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,732,395.84` vs AEMO Baseline `A$1,441,531.29` (**+290,864.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,657.09` vs AEMO Baseline `A$48,641.42` (**-5,984.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,778,601.56` (`586.4 MWh`) vs AEMO Baseline `A$1,497,205.06` (`595.2 MWh`) (**+281,396.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.07 | 10.21 | -27.5% |
| QLD1 | 12.04 | 8.94 | -25.7% |
| SA1 | 35.47 | 29.16 | -17.8% |
| TAS1 | 17.91 | 14.01 | -21.8% |
| VIC1 | 27.23 | 19.38 | -28.8% |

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
