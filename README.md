# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T20:05:00+11:00`
- **Published (Sydney):** `2026-12-21T19:57:09.632147+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `dd8649c9e59a61c98cef09273645ea2f284fb238d2d48f98c69cb43bba957e35`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 123.38 | **115.02** | 103.7 / 115.5 / 124.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 103.44 | **104.43** | 95.8 / 104.4 / 113.0 | +100.0 MW | +0.0 MW |
| **SA1** | 180.89 | **203.52** | 170.9 / 201.6 / 240.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 117.15 | **265.28** | 141.0 / 255.0 / 411.4 | +0.0 MW | -100.0 MW |
| **VIC1** | 131.44 | **442.01** | 195.2 / 415.5 / 715.5 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3423` (`v3`: 825 · `v4`: 1516 · `v5`: 1082)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,400,321.82` vs AEMO Baseline `A$1,121,104.48` (**+279,217.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,375,455.19` vs AEMO Baseline `A$1,096,455.89` (**+278,999.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,589.44` vs AEMO Baseline `A$44,533.61` (**-5,944.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,431,226.76` (`717.3 MWh`) vs AEMO Baseline `A$1,165,796.31` (`712.1 MWh`) (**+265,430.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.64 | 10.59 | -27.6% |
| QLD1 | 12.69 | 9.36 | -26.2% |
| SA1 | 34.67 | 28.60 | -17.5% |
| TAS1 | 15.35 | 11.87 | -22.7% |
| VIC1 | 16.33 | 12.54 | -23.2% |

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
