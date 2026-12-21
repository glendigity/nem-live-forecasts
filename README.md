# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T08:50:00+11:00`
- **Published (Sydney):** `2026-12-22T08:42:58.611366+11:00` (**`+122s`** before interval start)
- **SHA-256 Digest:** `fae6a19af1b41654dfe1c1c733e8a48bfbfa20bb690c90676900ac70403fe210`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0850.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **58.84** | 46.0 / 58.4 / 73.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **62.68** | 52.6 / 62.9 / 72.1 | +0.0 MW | +0.0 MW |
| **SA1** | -1.14 | **-3.87** | -14.2 / -3.0 / 3.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **12.61** | -8.2 / 9.3 / 44.3 | +0.0 MW | -100.0 MW |
| **VIC1** | -241.04 | **100.74** | 11.0 / 81.4 / 195.6 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3574` (`v3`: 825 · `v4`: 1516 · `v5`: 1233)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,512,335.75` vs AEMO Baseline `A$1,260,863.66` (**+251,472.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,486,442.83` vs AEMO Baseline `A$1,235,047.13` (**+251,395.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,995.88` vs AEMO Baseline `A$44,961.49` (**-5,965.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,523,215.92` (`356.6 MWh`) vs AEMO Baseline `A$1,272,946.06` (`281.3 MWh`) (**+250,269.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.37 | 10.31 | -28.3% |
| QLD1 | 12.29 | 9.10 | -26.0% |
| SA1 | 33.75 | 27.79 | -17.7% |
| TAS1 | 16.33 | 12.56 | -23.1% |
| VIC1 | 17.86 | 13.12 | -26.5% |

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
