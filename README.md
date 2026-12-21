# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T22:00:00+11:00`
- **Published (Sydney):** `2026-12-21T21:52:09.632724+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `2d8edd274994465ac929ad02b180e7e88b7f0aef11377c5a02732f5b40c455bb`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2200.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 104.89 | **99.94** | 92.1 / 100.2 / 107.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.30 | **95.37** | 88.5 / 95.3 / 102.3 | +0.0 MW | +0.0 MW |
| **SA1** | 105.55 | **107.81** | 96.0 / 107.6 / 119.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 94.31 | **96.52** | 87.2 / 96.2 / 106.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.82 | **97.66** | 85.5 / 97.2 / 111.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3446` (`v3`: 825 · `v4`: 1516 · `v5`: 1105)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,490,498.88` vs AEMO Baseline `A$1,237,614.70` (**+252,884.18**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,465,284.74` vs AEMO Baseline `A$1,212,600.89` (**+252,683.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,593.82` vs AEMO Baseline `A$44,544.40` (**-5,950.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,487,378.77` (`390.5 MWh`) vs AEMO Baseline `A$1,241,086.57` (`416.3 MWh`) (**+246,292.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.60 | 10.56 | -27.7% |
| QLD1 | 12.64 | 9.33 | -26.2% |
| SA1 | 34.68 | 28.58 | -17.6% |
| TAS1 | 16.48 | 12.65 | -23.2% |
| VIC1 | 17.89 | 13.22 | -26.1% |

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
