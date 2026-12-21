# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T05:45:00+11:00`
- **Published (Sydney):** `2026-12-22T05:37:43.292787+11:00` (**`+137s`** before interval start)
- **SHA-256 Digest:** `622fd022b573ee316bb0a523414435b35fc28aa66c54453ebc29c6fc169a0f89`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0545.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.00 | **106.48** | 92.8 / 107.4 / 117.6 | +100.0 MW | +100.0 MW |
| **QLD1** | 101.49 | **98.70** | 88.1 / 99.1 / 107.8 | +100.0 MW | +100.0 MW |
| **SA1** | 48.75 | **53.81** | 40.4 / 53.1 / 68.9 | -100.0 MW | -100.0 MW |
| **TAS1** | 8.55 | **25.40** | 9.2 / 23.2 / 47.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 8.00 | **26.05** | 11.1 / 24.4 / 44.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3540` (`v3`: 825 · `v4`: 1516 · `v5`: 1199)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,503,296.16` vs AEMO Baseline `A$1,250,215.51` (**+253,080.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,477,741.16` vs AEMO Baseline `A$1,224,753.56` (**+252,987.60**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,790.98` vs AEMO Baseline `A$44,789.66` (**-5,998.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,514,110.96` (`321.8 MWh`) vs AEMO Baseline `A$1,264,512.62` (`264.6 MWh`) (**+249,598.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.43 | 10.37 | -28.2% |
| QLD1 | 12.37 | 9.14 | -26.0% |
| SA1 | 33.99 | 28.00 | -17.6% |
| TAS1 | 16.26 | 12.48 | -23.2% |
| VIC1 | 17.73 | 13.08 | -26.2% |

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
