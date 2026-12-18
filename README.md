# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T06:35:00+11:00`
- **Published (Sydney):** `2026-12-19T06:27:09.282093+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `445b424d86c2a32002f63e46de5ac28d486b275c5006e23e79f7936229a464e7`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0635.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.84 | **103.61** | 91.5 / 104.2 / 113.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **92.31** | 83.6 / 92.5 / 100.1 | +0.0 MW | +0.0 MW |
| **SA1** | 81.67 | **70.77** | 48.2 / 72.5 / 87.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.21 | **65.71** | 47.1 / 67.8 / 77.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 52.13 | **43.66** | 24.1 / 44.6 / 60.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2712` (`v3`: 825 · `v4`: 1516 · `v5`: 371)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,789.51` vs AEMO Baseline `A$1,020,533.37` (**+223,256.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,224,087.38` vs AEMO Baseline `A$1,000,605.98` (**+223,481.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,535.61` vs AEMO Baseline `A$36,518.43` (**-4,982.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,536.65` (`51.1 MWh`) vs AEMO Baseline `A$996,428.64` (`54.9 MWh`) (**+218,108.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.17 | 11.22 | -30.6% |
| QLD1 | 14.14 | 10.33 | -26.9% |
| SA1 | 40.10 | 33.68 | -16.0% |
| TAS1 | 15.23 | 11.92 | -21.7% |
| VIC1 | 15.56 | 12.56 | -19.3% |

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
