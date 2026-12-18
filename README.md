# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T22:35:00+11:00`
- **Published (Sydney):** `2026-12-18T22:27:46.791026+11:00` (**`+134s`** before interval start)
- **SHA-256 Digest:** `0e002bbaea89d3bd26e379523da8bd54d497b46e90c092f64a9c438cbc73c603`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-2235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.88 | **115.34** | 102.6 / 116.0 / 126.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 110.05 | **110.19** | 100.7 / 110.3 / 119.2 | +0.0 MW | +0.0 MW |
| **SA1** | 76.97 | **75.71** | 62.7 / 76.4 / 86.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 61.60 | **60.49** | 52.9 / 60.8 / 66.7 | +100.0 MW | +0.0 MW |
| **VIC1** | 20.48 | **26.27** | 14.7 / 24.8 / 41.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2619` (`v3`: 825 · `v4`: 1516 · `v5`: 278)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,217,988.63` vs AEMO Baseline `A$973,320.26` (**+244,668.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,198,732.14` vs AEMO Baseline `A$953,969.75` (**+244,762.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,304.07` vs AEMO Baseline `A$36,219.81` (**-4,915.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,216,270.21` (`417.4 MWh`) vs AEMO Baseline `A$997,448.43` (`663.9 MWh`) (**+218,821.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.39 | 11.44 | -30.2% |
| QLD1 | 14.52 | 10.58 | -27.1% |
| SA1 | 41.04 | 34.56 | -15.8% |
| TAS1 | 15.46 | 12.06 | -22.0% |
| VIC1 | 15.46 | 12.52 | -19.0% |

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
