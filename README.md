# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T04:10:00+11:00`
- **Published (Sydney):** `2026-12-21T04:02:10.267945+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `b7c3d3ed8ff3699c976d6469433df9f7727b928d8fbc7a3ae03c0d3d4d822864`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **96.32** | 86.5 / 96.9 / 104.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 87.36 | **87.20** | 79.6 / 87.2 / 94.5 | +100.0 MW | +100.0 MW |
| **SA1** | 99.96 | **100.17** | 86.9 / 99.8 / 114.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 97.25 | **94.59** | 84.8 / 94.8 / 103.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.86 | **93.41** | 83.1 / 93.6 / 103.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3242` (`v3`: 825 · `v4`: 1516 · `v5`: 901)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,361,987.21` vs AEMO Baseline `A$1,104,492.05` (**+257,495.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,338,841.62` vs AEMO Baseline `A$1,081,416.17` (**+257,425.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,510.80` vs AEMO Baseline `A$42,283.61` (**-5,772.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,887.73` (`419.0 MWh`) vs AEMO Baseline `A$1,131,183.35` (`584.4 MWh`) (**+236,704.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.88 | 10.62 | -28.6% |
| QLD1 | 12.78 | 9.51 | -25.6% |
| SA1 | 35.00 | 29.44 | -15.9% |
| TAS1 | 14.99 | 11.69 | -22.0% |
| VIC1 | 15.99 | 12.32 | -23.0% |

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
