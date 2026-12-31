# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T02:30:00+11:00`
- **Published (Sydney):** `2027-01-01T02:22:09.904988+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `acac0f979408b6b03f5d50d479e8d7168dc5165f10d3c7ff744ae1bea688d912`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.09 | **91.61** | 82.6 / 91.7 / 100.4 | +100.0 MW | +0.0 MW |
| **QLD1** | 91.51 | **94.87** | 86.4 / 94.6 / 104.0 | +0.0 MW | +0.0 MW |
| **SA1** | 94.30 | **94.79** | 85.8 / 94.7 / 103.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 93.77 | **92.02** | 84.1 / 92.4 / 98.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.00 | **93.71** | 85.3 / 93.8 / 102.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6219` (`v3`: 825 · `v4`: 1516 · `v5`: 3878)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,460,096.19` vs AEMO Baseline `A$2,043,489.53` (**+416,606.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,413,967.61` vs AEMO Baseline `A$2,000,262.66` (**+413,704.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,082.79` vs AEMO Baseline `A$70,940.74` (**-8,857.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,507,402.58` (`835.9 MWh`) vs AEMO Baseline `A$2,104,063.14` (`852.9 MWh`) (**+403,339.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.88 | 9.18 | -22.7% |
| QLD1 | 10.90 | 8.12 | -25.5% |
| SA1 | 26.52 | 21.56 | -18.7% |
| TAS1 | 19.48 | 13.54 | -30.5% |
| VIC1 | 22.64 | 16.27 | -28.1% |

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
