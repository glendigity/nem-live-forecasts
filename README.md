# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T04:40:00+11:00`
- **Published (Sydney):** `2026-12-22T04:32:09.859432+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `25e117d144dfa2beec47a0746150f0f159d14c002b54e5548dd82867b2e77bf2`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0440.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 111.69 | **102.78** | 91.3 / 103.1 / 113.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.83 | **92.84** | 83.4 / 92.7 / 102.2 | +0.0 MW | +0.0 MW |
| **SA1** | 42.65 | **41.47** | 32.6 / 41.4 / 50.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.14 | **4.26** | -5.1 / 2.6 / 18.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.03 | **2.15** | -5.7 / 1.4 / 12.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3523` (`v3`: 825 · `v4`: 1516 · `v5`: 1182)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,116.54` vs AEMO Baseline `A$1,240,276.28` (**+259,840.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,644.87` vs AEMO Baseline `A$1,214,931.00` (**+259,713.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,759.43` vs AEMO Baseline `A$44,756.30` (**-5,996.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,516,322.78` (`311.9 MWh`) vs AEMO Baseline `A$1,268,638.12` (`374.4 MWh`) (**+247,684.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.46 | 10.41 | -28.0% |
| QLD1 | 12.42 | 9.18 | -26.0% |
| SA1 | 34.13 | 28.11 | -17.6% |
| TAS1 | 16.31 | 12.52 | -23.2% |
| VIC1 | 17.78 | 13.11 | -26.2% |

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
