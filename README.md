# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T14:55:00+11:00`
- **Published (Sydney):** `2026-12-22T14:47:13.996382+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `3d66533b6c02252490c2e234258866fd707c1a2581346365ed182604f6098cd8`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1455.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.05 | **102.01** | 88.5 / 102.4 / 114.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.52 | **96.19** | 85.0 / 96.0 / 108.1 | +0.0 MW | +0.0 MW |
| **SA1** | 129.00 | **137.17** | 70.6 / 137.6 / 207.3 | -100.0 MW | -100.0 MW |
| **TAS1** | 29.20 | **55.78** | 22.1 / 50.3 / 109.5 | +0.0 MW | -100.0 MW |
| **VIC1** | 15.00 | **63.41** | 10.6 / 50.0 / 157.3 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3640` (`v3`: 825 · `v4`: 1516 · `v5`: 1299)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,536,810.13` vs AEMO Baseline `A$1,293,076.79` (**+243,733.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,510,208.05` vs AEMO Baseline `A$1,266,495.26` (**+243,712.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,621.63` vs AEMO Baseline `A$45,568.55` (**-5,946.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,542,295.39` (`423.5 MWh`) vs AEMO Baseline `A$1,291,673.67` (`237.5 MWh`) (**+250,621.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.21 | 10.25 | -27.9% |
| QLD1 | 12.16 | 9.00 | -25.9% |
| SA1 | 33.66 | 27.66 | -17.8% |
| TAS1 | 16.73 | 12.88 | -23.0% |
| VIC1 | 19.01 | 13.72 | -27.8% |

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
