# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T09:45:00+11:00`
- **Published (Sydney):** `2026-12-26T09:38:18.972091+11:00` (**`+102s`** before interval start)
- **SHA-256 Digest:** `42f1362847d63235ec48c8efc5ec9e15e19dcf61c3468e56f2ce5f669efe3c56`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0945.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 8.00 | **11.86** | 5.2 / 11.5 / 19.8 | +0.0 MW | +0.0 MW |
| **QLD1** | -4.31 | **-6.21** | -10.0 / -6.1 / -2.9 | +0.0 MW | +0.0 MW |
| **SA1** | -27.46 | **-5.61** | -25.0 / -7.7 / 20.0 | +85.0 MW | +0.0 MW |
| **TAS1** | 0.10 | **-4.81** | -15.2 / -4.6 / 5.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-18.64** | -24.8 / -18.2 / -14.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4686` (`v3`: 825 · `v4`: 1516 · `v5`: 2345)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,932,089.00` vs AEMO Baseline `A$1,610,931.14` (**+321,157.85**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,898,244.18` vs AEMO Baseline `A$1,578,255.65` (**+319,988.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,288.25` vs AEMO Baseline `A$54,416.75` (**-6,128.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,946,532.43` (`450.2 MWh`) vs AEMO Baseline `A$1,632,672.40` (`440.9 MWh`) (**+313,860.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.92 | 9.66 | -25.3% |
| QLD1 | 10.95 | 8.17 | -25.5% |
| SA1 | 29.69 | 24.65 | -17.0% |
| TAS1 | 19.30 | 13.56 | -29.7% |
| VIC1 | 23.97 | 17.19 | -28.3% |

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
