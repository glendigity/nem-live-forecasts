# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T23:50:00+11:00`
- **Published (Sydney):** `2026-12-31T23:42:47.319241+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `08253b78ed8131cbce27768acc158f86d60af27f6799d1aa791306ba37fdbe8c`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-2350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.92 | **85.52** | 79.5 / 85.3 / 92.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 82.59 | **89.00** | 82.1 / 88.4 / 97.8 | +0.0 MW | +0.0 MW |
| **SA1** | 82.63 | **84.48** | 75.4 / 84.1 / 94.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 84.61 | **86.02** | 79.5 / 85.8 / 93.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **82.56** | 75.3 / 82.4 / 90.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6191` (`v3`: 825 · `v4`: 1516 · `v5`: 3850)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,459,428.56` vs AEMO Baseline `A$2,043,489.53` (**+415,939.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,413,308.32` vs AEMO Baseline `A$2,000,262.66` (**+413,045.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,815.80` vs AEMO Baseline `A$70,673.61` (**-8,857.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,503,210.79` (`845.0 MWh`) vs AEMO Baseline `A$2,099,824.32` (`852.9 MWh`) (**+403,386.47**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.92 | 9.21 | -22.7% |
| QLD1 | 10.92 | 8.15 | -25.4% |
| SA1 | 26.62 | 21.65 | -18.7% |
| TAS1 | 19.55 | 13.59 | -30.5% |
| VIC1 | 22.72 | 16.33 | -28.1% |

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
