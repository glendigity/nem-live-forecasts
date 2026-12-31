# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T13:20:00+11:00`
- **Published (Sydney):** `2026-12-31T13:12:20.969487+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `1478f96e0729003a672aa4a5515ca9c0c142ac4c2be8616c1607a22bde53797d`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.37 | **102.87** | 90.3 / 103.0 / 114.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 8.00 | **60.29** | 26.3 / 61.0 / 90.8 | +0.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-12.21** | -24.5 / -11.0 / -4.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **38.11** | -0.2 / 38.2 / 75.5 | +100.0 MW | -100.0 MW |
| **VIC1** | -8.01 | **0.88** | -9.5 / 0.1 / 13.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6076` (`v3`: 825 · `v4`: 1516 · `v5`: 3735)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,414,159.10` vs AEMO Baseline `A$2,020,443.64` (**+393,715.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,819.56` vs AEMO Baseline `A$1,978,046.26` (**+390,773.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,165.86` vs AEMO Baseline `A$69,981.01` (**-8,815.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,437,551.98` (`526.5 MWh`) vs AEMO Baseline `A$2,044,412.92` (`389.1 MWh`) (**+393,139.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.99 | 9.22 | -23.1% |
| QLD1 | 10.93 | 8.13 | -25.7% |
| SA1 | 26.71 | 21.60 | -19.2% |
| TAS1 | 19.77 | 13.67 | -30.9% |
| VIC1 | 23.00 | 16.52 | -28.2% |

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
