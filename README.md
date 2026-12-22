# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T05:00:00+11:00`
- **Published (Sydney):** `2026-12-23T04:52:11.522138+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `0fddd8119a37d89b253b29296899accf216ccc3165ddabc2a7700bc2b551eee3`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.93 | **85.27** | 77.2 / 84.9 / 94.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 83.13 | **88.81** | 81.2 / 88.2 / 97.9 | +0.0 MW | +0.0 MW |
| **SA1** | 64.80 | **60.49** | 41.4 / 61.4 / 76.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.11 | **72.80** | 60.2 / 73.1 / 84.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 71.15 | **69.58** | 56.3 / 69.6 / 82.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3803` (`v3`: 825 · `v4`: 1516 · `v5`: 1462)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,012.10` vs AEMO Baseline `A$1,540,115.75` (**+293,896.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,176.81` vs AEMO Baseline `A$1,511,377.85` (**+293,798.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,873.92` vs AEMO Baseline `A$49,935.61` (**-6,061.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,813,268.44` (`28.1 MWh`) vs AEMO Baseline `A$1,530,399.18` (`87.7 MWh`) (**+282,869.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.87 | 10.06 | -27.4% |
| QLD1 | 11.90 | 8.83 | -25.8% |
| SA1 | 35.05 | 28.86 | -17.6% |
| TAS1 | 17.81 | 13.95 | -21.7% |
| VIC1 | 27.24 | 19.39 | -28.8% |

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
