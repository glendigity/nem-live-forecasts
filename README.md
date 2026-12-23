# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T19:30:00+11:00`
- **Published (Sydney):** `2026-12-23T19:22:47.901069+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `7dda244f612aecfc0900748de8000422e18756575a516ba721d569118f095827`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 81.56 | **80.75** | 73.9 / 80.6 / 88.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.69 | **92.19** | 84.2 / 91.6 / 102.0 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-8.90** | -12.6 / -8.9 / -5.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.15 | **-0.18** | -20.2 / -1.8 / 25.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-8.86** | -12.7 / -8.9 / -5.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3970` (`v3`: 825 · `v4`: 1516 · `v5`: 1629)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,021.19` vs AEMO Baseline `A$1,537,465.88` (**+294,555.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,801,821.40` vs AEMO Baseline `A$1,507,542.27` (**+294,279.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,832.18` vs AEMO Baseline `A$50,925.59` (**-6,093.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,855,983.31` (`756.4 MWh`) vs AEMO Baseline `A$1,565,963.55` (`694.7 MWh`) (**+290,019.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.77 | 10.11 | -26.6% |
| QLD1 | 11.80 | 8.78 | -25.6% |
| SA1 | 33.85 | 27.91 | -17.5% |
| TAS1 | 18.14 | 13.86 | -23.6% |
| VIC1 | 26.40 | 18.90 | -28.4% |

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
