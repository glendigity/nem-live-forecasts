# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T20:00:00+11:00`
- **Published (Sydney):** `2026-12-21T19:52:16.488529+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `7225154eb5e3f2bc31bc16186404c04377d6182b8a11953656b9cce350b1fd71`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 115.72 | **112.33** | 101.1 / 112.6 / 123.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **98.72** | 89.3 / 98.5 / 108.7 | +0.0 MW | +0.0 MW |
| **SA1** | 180.89 | **207.45** | 168.3 / 204.9 / 253.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 119.89 | **285.27** | 144.0 / 265.5 / 473.8 | +0.0 MW | -100.0 MW |
| **VIC1** | 133.55 | **486.36** | 203.7 / 448.8 / 816.0 | +100.0 MW | -100.0 MW |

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
