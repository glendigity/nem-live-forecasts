# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T06:15:00+11:00`
- **Published (Sydney):** `2026-12-28T06:07:31.601151+11:00` (**`+149s`** before interval start)
- **SHA-256 Digest:** `bfc7ca34b20f4269cf60e86ea001a495e0d832ab033a1dbcb7215a3e9edc2295`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0615.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.38 | **118.11** | 104.7 / 119.1 / 128.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 116.44 | **106.35** | 95.1 / 106.9 / 115.7 | +100.0 MW | +0.0 MW |
| **SA1** | 138.46 | **130.04** | 113.4 / 130.2 / 145.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 125.32 | **110.74** | 96.4 / 111.8 / 121.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 136.07 | **122.10** | 108.9 / 122.8 / 133.0 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5183` (`v3`: 825 · `v4`: 1516 · `v5`: 2842)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,109,593.77` vs AEMO Baseline `A$1,735,597.28` (**+373,996.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,071,719.73` vs AEMO Baseline `A$1,699,734.11` (**+371,985.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,944.66` vs AEMO Baseline `A$58,004.97` (**-7,060.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,086,611.65` (`181.3 MWh`) vs AEMO Baseline `A$1,743,929.31` (`377.0 MWh`) (**+342,682.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.47 | 9.40 | -24.6% |
| QLD1 | 10.56 | 7.93 | -24.9% |
| SA1 | 27.79 | 23.00 | -17.3% |
| TAS1 | 18.89 | 13.11 | -30.6% |
| VIC1 | 22.51 | 16.20 | -28.0% |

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
