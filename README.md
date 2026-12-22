# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T11:25:00+11:00`
- **Published (Sydney):** `2026-12-22T11:17:17.680981+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `50972bcf50bc75077ab4ff370e317265a7bcc01ad72bfa4442e16d7cacda0325`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **83.01** | 72.2 / 82.7 / 94.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.86 | **80.70** | 70.5 / 80.3 / 92.2 | +0.0 MW | +0.0 MW |
| **SA1** | -1.14 | **-3.57** | -13.7 / -3.2 / 4.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 265.12 | **82.77** | 24.7 / 75.5 / 176.1 | +100.0 MW | +100.0 MW |
| **VIC1** | 259.22 | **119.47** | 34.9 / 102.3 / 270.5 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3602` (`v3`: 825 · `v4`: 1516 · `v5`: 1261)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,514,746.65` vs AEMO Baseline `A$1,267,334.66` (**+247,411.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,488,503.74` vs AEMO Baseline `A$1,241,198.13` (**+247,305.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,234.34` vs AEMO Baseline `A$45,192.95` (**-5,958.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,531,788.96` (`528.8 MWh`) vs AEMO Baseline `A$1,279,529.71` (`352.3 MWh`) (**+252,259.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.32 | 10.29 | -28.1% |
| QLD1 | 12.23 | 9.06 | -25.9% |
| SA1 | 33.57 | 27.65 | -17.6% |
| TAS1 | 16.49 | 12.68 | -23.2% |
| VIC1 | 18.33 | 13.29 | -27.5% |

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
