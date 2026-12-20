# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T13:40:00+11:00`
- **Published (Sydney):** `2026-12-20T13:32:10.182172+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `053fe9b615015d42b3a863117842547d2424e1de97fe94413857cf95b5d35484`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.06 | **52.06** | 45.4 / 51.6 / 60.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 46.01 | **50.31** | 43.6 / 49.5 / 59.3 | +0.0 MW | +0.0 MW |
| **SA1** | -3.82 | **-7.35** | -16.6 / -6.4 / -2.0 | -100.0 MW | +0.0 MW |
| **TAS1** | 15.17 | **13.62** | 6.6 / 14.0 / 19.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -24.33 | **-30.48** | -48.2 / -29.3 / -16.1 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3071` (`v3`: 825 · `v4`: 1516 · `v5`: 730)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,518.52` vs AEMO Baseline `A$1,076,351.93` (**+227,166.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,582.57` vs AEMO Baseline `A$1,054,236.87` (**+227,345.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,791.73` vs AEMO Baseline `A$38,953.26` (**-5,161.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,848.49` (`320.9 MWh`) vs AEMO Baseline `A$1,090,396.62` (`384.2 MWh`) (**+228,451.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.26 | 10.86 | -28.8% |
| QLD1 | 13.18 | 9.76 | -25.9% |
| SA1 | 36.20 | 30.59 | -15.5% |
| TAS1 | 14.61 | 11.50 | -21.3% |
| VIC1 | 15.15 | 12.21 | -19.4% |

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
