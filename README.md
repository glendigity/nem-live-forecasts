# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T20:15:00+11:00`
- **Published (Sydney):** `2026-12-18T20:07:10.836640+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `0d4280552f18b48ab581cb665887142876d382cfe0149c026a1d3fe9652b01fd`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-2015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.01 | **105.10** | 93.1 / 105.5 / 116.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **104.49** | 94.0 / 104.5 / 114.7 | +0.0 MW | +0.0 MW |
| **SA1** | 71.22 | **70.31** | 57.6 / 70.7 / 81.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 49.38 | **48.72** | 40.5 / 49.0 / 55.9 | +100.0 MW | +0.0 MW |
| **VIC1** | 9.68 | **14.66** | 3.9 / 13.1 / 29.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2595` (`v3`: 825 · `v4`: 1516 · `v5`: 254)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,207,508.75` vs AEMO Baseline `A$971,038.66` (**+236,470.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,188,417.68` vs AEMO Baseline `A$951,713.16` (**+236,704.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,251.18` vs AEMO Baseline `A$36,139.20` (**-4,888.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,218,702.84` (`580.1 MWh`) vs AEMO Baseline `A$996,603.95` (`691.0 MWh`) (**+222,098.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.48 | -30.1% |
| QLD1 | 14.59 | 10.63 | -27.2% |
| SA1 | 41.31 | 34.81 | -15.7% |
| TAS1 | 15.51 | 12.11 | -21.9% |
| VIC1 | 15.49 | 12.57 | -18.8% |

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
