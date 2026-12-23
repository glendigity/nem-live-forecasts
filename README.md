# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T14:25:00+11:00`
- **Published (Sydney):** `2026-12-23T14:17:10.311663+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `f2d6b5aaab5fd526d1970e14363c8048564a0f2bf2830da03215c56abcb16e46`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1425.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.00 | **107.55** | 91.4 / 106.4 / 127.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 66.06 | **68.71** | 54.0 / 68.3 / 84.6 | +0.0 MW | +0.0 MW |
| **SA1** | -14.97 | **-16.48** | -22.7 / -16.1 / -11.7 | +0.0 MW | -100.0 MW |
| **TAS1** | 73.14 | **2.71** | -20.3 / -0.2 / 37.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -16.43 | **-17.36** | -23.3 / -17.2 / -12.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3911` (`v3`: 825 · `v4`: 1516 · `v5`: 1570)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,822,432.30` vs AEMO Baseline `A$1,537,265.25` (**+285,167.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,792,756.79` vs AEMO Baseline `A$1,507,951.71` (**+284,805.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,537.43` vs AEMO Baseline `A$50,613.02` (**-6,075.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,846,969.39` (`574.0 MWh`) vs AEMO Baseline `A$1,557,113.86` (`299.4 MWh`) (**+289,855.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.71 | 10.02 | -26.9% |
| QLD1 | 11.77 | 8.75 | -25.6% |
| SA1 | 34.20 | 28.21 | -17.5% |
| TAS1 | 17.79 | 13.86 | -22.1% |
| VIC1 | 26.66 | 19.02 | -28.7% |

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
