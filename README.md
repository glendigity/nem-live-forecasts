# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T13:10:00+11:00`
- **Published (Sydney):** `2026-12-24T13:02:12.902423+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `a6ce19e27685d78f3f0a13503c04eab41f97076bba2efb698df986735556e7d1`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 55.17 | **62.67** | 53.9 / 61.5 / 75.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 47.84 | **52.25** | 45.3 / 51.4 / 62.1 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-9.31** | -15.4 / -9.2 / -3.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -12.94 | **-13.98** | -20.3 / -14.1 / -7.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -12.11 | **-15.48** | -23.3 / -15.1 / -9.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4174` (`v3`: 825 · `v4`: 1516 · `v5`: 1833)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,855,978.68` vs AEMO Baseline `A$1,562,006.69` (**+293,972.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,824,679.38` vs AEMO Baseline `A$1,531,531.83` (**+293,147.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,737.17` vs AEMO Baseline `A$51,875.14` (**-6,137.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,876,286.17` (`627.1 MWh`) vs AEMO Baseline `A$1,580,299.61` (`297.4 MWh`) (**+295,986.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.56 | 9.98 | -26.4% |
| QLD1 | 11.61 | 8.64 | -25.6% |
| SA1 | 32.72 | 27.07 | -17.3% |
| TAS1 | 19.46 | 13.73 | -29.4% |
| VIC1 | 25.30 | 18.15 | -28.3% |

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
