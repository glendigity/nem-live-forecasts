# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T09:25:00+11:00`
- **Published (Sydney):** `2026-12-25T09:17:10.262509+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `2a3ec3c623481f827665f29fed36c7c1878da75227c1903aec21b6a68a841c82`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0925.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.41 | **24.90** | 17.7 / 24.2 / 34.7 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.25 | **-7.35** | -11.1 / -7.2 / -3.9 | +0.0 MW | +0.0 MW |
| **SA1** | -55.50 | **-53.73** | -63.4 / -53.3 / -45.9 | -100.0 MW | +0.0 MW |
| **TAS1** | -73.09 | **-62.41** | -76.1 / -63.2 / -46.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -68.41 | **-61.92** | -72.6 / -61.9 / -51.6 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4409` (`v3`: 825 · `v4`: 1516 · `v5`: 2068)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,892,414.89` vs AEMO Baseline `A$1,584,030.20` (**+308,384.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,859,876.82` vs AEMO Baseline `A$1,552,397.85` (**+307,478.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,788.50` vs AEMO Baseline `A$52,913.19` (**-6,124.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,906,695.63` (`347.8 MWh`) vs AEMO Baseline `A$1,605,268.73` (`315.3 MWh`) (**+301,426.90**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.18 | 9.76 | -25.9% |
| QLD1 | 11.36 | 8.45 | -25.6% |
| SA1 | 31.23 | 25.87 | -17.2% |
| TAS1 | 19.17 | 13.65 | -28.8% |
| VIC1 | 24.69 | 17.75 | -28.1% |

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
