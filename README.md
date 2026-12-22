# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T01:05:00+11:00`
- **Published (Sydney):** `2026-12-23T00:57:53.295176+11:00` (**`+127s`** before interval start)
- **SHA-256 Digest:** `a158f90a80d9a3afd1f0f07089f03c008f308a46a496e0fbc1e42b224f1d3057`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **113.11** | 104.1 / 113.2 / 121.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 104.31 | **108.01** | 100.4 / 107.5 / 116.9 | +0.0 MW | +0.0 MW |
| **SA1** | 98.82 | **96.54** | 84.1 / 97.0 / 107.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 101.48 | **98.53** | 89.4 / 99.0 / 106.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 109.84 | **108.31** | 97.4 / 108.2 / 119.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3756` (`v3`: 825 · `v4`: 1516 · `v5`: 1415)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,546.37` vs AEMO Baseline `A$1,534,912.34` (**+297,634.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,803,786.08` vs AEMO Baseline `A$1,506,348.19` (**+297,437.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,019.89` vs AEMO Baseline `A$49,036.66` (**-6,016.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,795,273.08` (`42.5 MWh`) vs AEMO Baseline `A$1,515,210.17` (`142.4 MWh`) (**+280,062.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.96 | 10.13 | -27.4% |
| QLD1 | 11.97 | 8.88 | -25.8% |
| SA1 | 35.40 | 29.12 | -17.8% |
| TAS1 | 17.97 | 14.06 | -21.7% |
| VIC1 | 27.52 | 19.57 | -28.9% |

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
