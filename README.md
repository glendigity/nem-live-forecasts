# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T04:00:00+11:00`
- **Published (Sydney):** `2026-12-23T03:53:04.184814+11:00` (**`+116s`** before interval start)
- **SHA-256 Digest:** `790daa275207387a09fe0b257b848a927184d95da0644ee58ca7adeade5eadef`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 88.84 | **87.57** | 80.5 / 87.3 / 95.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 84.25 | **88.78** | 81.9 / 88.2 / 97.3 | +0.0 MW | +0.0 MW |
| **SA1** | 68.79 | **66.27** | 52.9 / 66.9 / 77.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.18 | **72.37** | 62.9 / 72.1 / 82.5 | -100.0 MW | -100.0 MW |
| **VIC1** | 76.80 | **75.70** | 65.9 / 75.6 / 85.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3791` (`v3`: 825 · `v4`: 1516 · `v5`: 1450)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,219.27` vs AEMO Baseline `A$1,541,105.07` (**+293,114.20**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,399.39` vs AEMO Baseline `A$1,512,406.33` (**+292,993.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,629.46` vs AEMO Baseline `A$49,673.43` (**-6,043.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,812,189.25` (`28.1 MWh`) vs AEMO Baseline `A$1,529,590.44` (`80.0 MWh`) (**+282,598.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.90 | 10.09 | -27.4% |
| QLD1 | 11.92 | 8.86 | -25.7% |
| SA1 | 35.14 | 28.93 | -17.7% |
| TAS1 | 17.86 | 13.99 | -21.7% |
| VIC1 | 27.32 | 19.44 | -28.8% |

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
