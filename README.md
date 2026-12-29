# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T09:40:00+11:00`
- **Published (Sydney):** `2026-12-30T09:32:28.689210+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `3916450b79ad474edcf437227368e8c699cb541eedcc881013b6018252151439`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0940.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 95.93 | **102.48** | 91.4 / 101.8 / 116.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 84.25 | **87.17** | 78.0 / 86.6 / 98.5 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-7.15** | -13.3 / -7.1 / -1.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.12 | **-0.82** | -25.2 / -2.0 / 30.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -7.51 | **-7.07** | -12.3 / -7.2 / -1.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5759` (`v3`: 825 · `v4`: 1516 · `v5`: 3418)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,758.31` vs AEMO Baseline `A$1,945,934.76` (**+390,823.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,879.44` vs AEMO Baseline `A$1,905,727.97` (**+388,151.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,535.70` vs AEMO Baseline `A$65,146.46` (**-8,610.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,338,936.27` (`253.3 MWh`) vs AEMO Baseline `A$1,956,340.32` (`219.0 MWh`) (**+382,595.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.09 | 9.23 | -23.6% |
| QLD1 | 10.75 | 8.06 | -25.0% |
| SA1 | 27.60 | 22.31 | -19.2% |
| TAS1 | 20.05 | 13.78 | -31.3% |
| VIC1 | 23.75 | 17.06 | -28.1% |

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
