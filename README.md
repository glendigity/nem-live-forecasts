# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T16:35:00+11:00`
- **Published (Sydney):** `2026-12-21T16:27:18.683296+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `348d6e8798dccc98d297f656270e004faeafc4d00bcb5862a94ffc57a07a6bc1`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1635.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 57.32 | **80.10** | 63.8 / 78.8 / 100.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 49.39 | **83.48** | 64.1 / 82.0 / 107.1 | +0.0 MW | -100.0 MW |
| **SA1** | 84.43 | **130.82** | 94.2 / 121.6 / 195.9 | +0.0 MW | -100.0 MW |
| **TAS1** | 219.45 | **140.91** | 90.8 / 138.1 / 202.4 | +100.0 MW | +100.0 MW |
| **VIC1** | 245.33 | **197.01** | 118.2 / 191.7 / 295.3 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3382` (`v3`: 825 · `v4`: 1516 · `v5`: 1041)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,354,626.74` vs AEMO Baseline `A$1,101,859.32` (**+252,767.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,330,067.18` vs AEMO Baseline `A$1,077,557.79` (**+252,509.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,060.64` vs AEMO Baseline `A$43,874.77` (**-5,814.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,400,266.24` (`911.6 MWh`) vs AEMO Baseline `A$1,134,599.79` (`693.1 MWh`) (**+265,666.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.75 | 10.64 | -27.9% |
| QLD1 | 12.78 | 9.40 | -26.5% |
| SA1 | 34.48 | 28.70 | -16.8% |
| TAS1 | 14.83 | 11.53 | -22.2% |
| VIC1 | 15.72 | 12.08 | -23.2% |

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
