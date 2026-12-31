# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T17:50:00+11:00`
- **Published (Sydney):** `2026-12-31T17:42:09.594541+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `6417fb08fbd8ebb8d9f80e73dd33bd9c06685b6a7d63d165445357347bd10aa4`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 111.16 | **109.52** | 96.7 / 110.1 / 120.1 | +100.0 MW | +0.0 MW |
| **QLD1** | 117.55 | **126.65** | 114.4 / 125.7 / 141.9 | +100.0 MW | +0.0 MW |
| **SA1** | -100.00 | **-62.38** | -102.9 / -61.2 / -25.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-2.79** | -10.6 / -3.6 / 7.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-17.06** | -40.2 / -16.9 / 5.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6122` (`v3`: 825 · `v4`: 1516 · `v5`: 3781)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,442,862.53` vs AEMO Baseline `A$2,039,569.87` (**+403,292.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,397,056.77` vs AEMO Baseline `A$1,996,546.70` (**+400,510.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,593.28` vs AEMO Baseline `A$70,442.46` (**-8,849.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,478,799.31` (`889.5 MWh`) vs AEMO Baseline `A$2,080,449.02` (`899.2 MWh`) (**+398,350.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.24 | -22.8% |
| QLD1 | 10.98 | 8.18 | -25.5% |
| SA1 | 26.76 | 21.79 | -18.6% |
| TAS1 | 19.69 | 13.67 | -30.6% |
| VIC1 | 22.89 | 16.45 | -28.1% |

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
