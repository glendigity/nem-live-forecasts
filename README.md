# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T05:20:00+11:00`
- **Published (Sydney):** `2026-12-29T05:12:53.970708+11:00` (**`+127s`** before interval start)
- **SHA-256 Digest:** `26a538b4283cca4b70a65838006f6f737083cf0b259781d34c589bce0ee953d0`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0520.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **112.66** | 104.1 / 112.9 / 120.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 112.60 | **115.03** | 106.6 / 114.6 / 124.5 | +0.0 MW | +0.0 MW |
| **SA1** | 48.72 | **41.49** | 29.9 / 42.1 / 50.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.10 | **31.01** | 10.6 / 31.2 / 51.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **0.82** | -2.9 / 0.5 / 5.4 | +0.0 MW | +0.0 MW |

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
