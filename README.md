# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T06:25:00+11:00`
- **Published (Sydney):** `2026-12-29T06:17:11.566747+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `a1c8cce87d75829f92e320afa07bc6eaf188d7f6cd9f61a6151ad7c87da7dc5c`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.06 | **103.33** | 94.1 / 103.6 / 111.9 | +0.0 MW | +100.0 MW |
| **QLD1** | 105.10 | **106.82** | 97.9 / 106.5 / 116.5 | +0.0 MW | +0.0 MW |
| **SA1** | 38.02 | **33.83** | 22.8 / 34.1 / 43.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.10 | **35.44** | 11.7 / 35.7 / 59.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **1.10** | -3.1 / 0.7 / 6.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5458` (`v3`: 825 · `v4`: 1516 · `v5`: 3117)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,395.10` vs AEMO Baseline `A$1,815,392.44` (**+375,002.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,369.60` vs AEMO Baseline `A$1,777,835.45` (**+372,534.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,261.82` vs AEMO Baseline `A$59,567.51` (**-7,305.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,173,897.18` (`174.0 MWh`) vs AEMO Baseline `A$1,812,324.43` (`198.2 MWh`) (**+361,572.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.27 | 9.31 | -24.1% |
| QLD1 | 10.47 | 7.92 | -24.4% |
| SA1 | 27.81 | 22.45 | -19.3% |
| TAS1 | 18.64 | 12.97 | -30.4% |
| VIC1 | 22.06 | 15.90 | -27.9% |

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
