# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T20:45:00+11:00`
- **Published (Sydney):** `2026-12-30T20:37:14.430416+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `5557430375869772e649cd25040bf50f9c95715f3e4e283389aef07c3ee851f7`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2045.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.49 | **110.64** | 102.4 / 110.0 / 120.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 142.00 | **153.18** | 137.3 / 151.4 / 174.7 | +0.0 MW | -100.0 MW |
| **SA1** | 96.04 | **96.92** | 88.1 / 96.8 / 106.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.62 | **91.58** | 83.7 / 91.4 / 100.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.00 | **94.27** | 86.7 / 94.2 / 102.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5889` (`v3`: 825 · `v4`: 1516 · `v5`: 3548)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,345,628.67` vs AEMO Baseline `A$1,952,628.75` (**+392,999.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,301,609.72` vs AEMO Baseline `A$1,911,453.07` (**+390,156.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,556.30` vs AEMO Baseline `A$67,168.90` (**-8,612.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,387,750.40` (`803.6 MWh`) vs AEMO Baseline `A$1,993,477.81` (`710.9 MWh`) (**+394,272.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.14 | 9.34 | -23.1% |
| QLD1 | 10.97 | 8.14 | -25.8% |
| SA1 | 27.08 | 21.91 | -19.1% |
| TAS1 | 19.98 | 13.71 | -31.4% |
| VIC1 | 23.40 | 16.80 | -28.2% |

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
