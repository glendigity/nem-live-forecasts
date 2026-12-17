# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T05:55:00+11:00`
- **Published (Sydney):** `2026-12-18T05:47:11.254595+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `cad39378d183643503aaad304386f8ceea2648381a5886b743d4b7f9ec626073`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.71 | **125.80** | 114.3 / 125.6 / 137.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 128.69 | **132.04** | 121.4 / 131.6 / 143.7 | +0.0 MW | +0.0 MW |
| **SA1** | 100.28 | **84.39** | 64.9 / 85.8 / 99.1 | +85.0 MW | +100.0 MW |
| **TAS1** | 85.07 | **72.53** | 49.1 / 74.5 / 89.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 105.03 | **71.87** | 42.7 / 72.7 / 99.0 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2427` (`v3`: 825 · `v4`: 1516 · `v5`: 86)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,511.28` vs AEMO Baseline `A$946,538.78` (**+230,972.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,677.08` vs AEMO Baseline `A$928,418.53` (**+231,258.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,772.68` vs AEMO Baseline `A$34,603.76` (**-4,831.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,159,326.99` (`191.0 MWh`) vs AEMO Baseline `A$950,021.44` (`392.5 MWh`) (**+209,305.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.62 | 11.38 | -31.5% |
| QLD1 | 14.53 | 10.66 | -26.6% |
| SA1 | 43.55 | 36.64 | -15.9% |
| TAS1 | 15.72 | 12.14 | -22.8% |
| VIC1 | 15.95 | 12.82 | -19.6% |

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
