# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T04:20:00+11:00`
- **Published (Sydney):** `2026-12-20T04:12:15.948555+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `6ec6e805e4ae480f30b053381a9443e89d209e5af6c84a213b506135f7095213`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0420.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.93 | **80.29** | 73.7 / 80.6 / 86.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.06 | **75.26** | 69.8 / 75.3 / 80.6 | +0.0 MW | +0.0 MW |
| **SA1** | 68.20 | **67.26** | 59.3 / 67.4 / 74.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 76.03 | **73.67** | 67.0 / 74.0 / 79.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 72.26 | **69.74** | 63.0 / 70.0 / 75.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2967` (`v3`: 825 · `v4`: 1516 · `v5`: 626)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,298,173.20` vs AEMO Baseline `A$1,055,162.12` (**+243,011.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,276,844.98` vs AEMO Baseline `A$1,033,730.39` (**+243,114.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,129.07` vs AEMO Baseline `A$38,253.03` (**-5,123.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,289,456.06` (`227.6 MWh`) vs AEMO Baseline `A$1,077,508.55` (`573.5 MWh`) (**+211,947.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.53 | 10.99 | -29.2% |
| QLD1 | 13.42 | 9.92 | -26.1% |
| SA1 | 37.34 | 31.48 | -15.7% |
| TAS1 | 14.73 | 11.71 | -20.5% |
| VIC1 | 15.23 | 12.40 | -18.6% |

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
