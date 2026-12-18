# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T23:05:00+11:00`
- **Published (Sydney):** `2026-12-18T22:57:11.255336+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `881da606f47107356d19b7004719d840a1e06d6dc37404d98c177a1f03e2bc14`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-2305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.88 | **112.06** | 100.0 / 112.5 / 122.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 107.73 | **106.05** | 97.4 / 106.0 / 114.8 | +0.0 MW | +100.0 MW |
| **SA1** | 81.73 | **77.94** | 54.6 / 78.0 / 101.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 72.73 | **68.69** | 57.0 / 69.3 / 77.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 40.00 | **36.27** | 25.5 / 36.2 / 47.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2625` (`v3`: 825 · `v4`: 1516 · `v5`: 284)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,217,988.63` vs AEMO Baseline `A$973,320.26` (**+244,668.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,198,732.14` vs AEMO Baseline `A$953,969.75` (**+244,762.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,325.39` vs AEMO Baseline `A$36,241.13` (**-4,915.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,215,058.82` (`417.4 MWh`) vs AEMO Baseline `A$996,370.24` (`663.9 MWh`) (**+218,688.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.38 | 11.43 | -30.2% |
| QLD1 | 14.50 | 10.57 | -27.1% |
| SA1 | 40.95 | 34.49 | -15.8% |
| TAS1 | 15.45 | 12.04 | -22.0% |
| VIC1 | 15.44 | 12.51 | -19.0% |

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
