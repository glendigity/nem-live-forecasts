# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T14:25:00+11:00`
- **Published (Sydney):** `2026-12-21T14:17:09.013935+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `72f361a422db75160ab8f111d9812b6cb16c36e2d76032114370522f997f031c`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1425.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 61.02 | **65.15** | 55.6 / 65.0 / 75.2 | +0.0 MW | -100.0 MW |
| **QLD1** | 52.25 | **50.52** | 40.7 / 50.8 / 59.6 | -100.0 MW | +0.0 MW |
| **SA1** | 64.12 | **78.30** | 55.4 / 75.5 / 109.7 | -100.0 MW | +0.0 MW |
| **TAS1** | 71.51 | **72.02** | 60.0 / 72.1 / 83.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 63.18 | **70.87** | 57.7 / 69.5 / 88.4 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3359` (`v3`: 825 · `v4`: 1516 · `v5`: 1018)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,384,065.72` vs AEMO Baseline `A$1,132,175.03` (**+251,890.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,360,015.96` vs AEMO Baseline `A$1,108,348.51` (**+251,667.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,365.40` vs AEMO Baseline `A$43,167.98` (**-5,802.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,396,477.94` (`475.0 MWh`) vs AEMO Baseline `A$1,139,653.07` (`271.9 MWh`) (**+256,824.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.83 | 10.67 | -28.1% |
| QLD1 | 12.76 | 9.41 | -26.3% |
| SA1 | 34.36 | 28.79 | -16.2% |
| TAS1 | 14.84 | 11.53 | -22.3% |
| VIC1 | 15.74 | 12.06 | -23.4% |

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
