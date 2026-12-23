# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T23:10:00+11:00`
- **Published (Sydney):** `2026-12-23T23:02:10.841290+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `7c80bc87a5a16b5a518d27f9f3b548e1b60f2f1d4855fe2c2783e7b3df960810`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-2310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 77.56 | **78.58** | 71.2 / 78.3 / 87.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 88.55 | **104.20** | 91.9 / 103.2 / 119.4 | +0.0 MW | +0.0 MW |
| **SA1** | 26.85 | **25.41** | 18.5 / 25.5 / 31.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 101.13 | **5.67** | -20.6 / 4.0 / 41.5 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **-0.86** | -5.8 / -1.0 / 4.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4011` (`v3`: 825 · `v4`: 1516 · `v5`: 1670)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,505.61` vs AEMO Baseline `A$1,537,957.46` (**+294,548.14**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,802,264.15` vs AEMO Baseline `A$1,507,983.86` (**+294,280.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,941.48` vs AEMO Baseline `A$51,039.27` (**-6,097.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,857,154.36` (`744.6 MWh`) vs AEMO Baseline `A$1,566,557.72` (`657.2 MWh`) (**+290,596.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.67 | 10.05 | -26.5% |
| QLD1 | 11.73 | 8.73 | -25.6% |
| SA1 | 33.54 | 27.68 | -17.5% |
| TAS1 | 18.46 | 13.85 | -25.0% |
| VIC1 | 26.14 | 18.73 | -28.4% |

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
