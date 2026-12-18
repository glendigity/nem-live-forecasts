# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T05:20:00+11:00`
- **Published (Sydney):** `2026-12-19T05:12:09.371749+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `0a585fa5a9e43283e69038f9e0f7f3b4ad0b6b97f1405c955e50c47b86b411ca`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0520.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.00 | **113.84** | 103.2 / 114.4 / 122.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 103.85 | **102.32** | 95.0 / 102.3 / 109.6 | +0.0 MW | +0.0 MW |
| **SA1** | 85.26 | **78.17** | 64.3 / 79.1 / 88.6 | +0.0 MW | +100.0 MW |
| **TAS1** | 72.29 | **66.19** | 54.6 / 67.1 / 74.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 38.32 | **34.90** | 24.4 / 34.9 / 45.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2700` (`v3`: 825 · `v4`: 1516 · `v5`: 359)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,057.54` vs AEMO Baseline `A$1,016,918.71` (**+226,138.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,377.91` vs AEMO Baseline `A$997,037.98` (**+226,339.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,503.70` vs AEMO Baseline `A$36,505.29` (**-5,001.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,219,799.69` (`58.8 MWh`) vs AEMO Baseline `A$1,002,370.23` (`105.5 MWh`) (**+217,429.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.20 | 11.24 | -30.6% |
| QLD1 | 14.19 | 10.36 | -27.0% |
| SA1 | 40.25 | 33.78 | -16.1% |
| TAS1 | 15.28 | 11.95 | -21.8% |
| VIC1 | 15.55 | 12.53 | -19.4% |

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
