# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T12:50:00+11:00`
- **Published (Sydney):** `2026-12-22T12:43:16.810613+11:00` (**`+104s`** before interval start)
- **SHA-256 Digest:** `923bf8ecf6799ce38c04ea6e5e1201fef0b044dd57dee0817b3a3d8a53aff3c1`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1250.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.16 | **86.97** | 71.6 / 86.9 / 103.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.90 | **88.25** | 74.9 / 88.0 / 102.5 | +0.0 MW | +0.0 MW |
| **SA1** | -167.67 | **-39.78** | -149.6 / -33.7 / 43.9 | -100.0 MW | -100.0 MW |
| **TAS1** | 32.33 | **29.91** | 17.2 / 29.7 / 43.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 20.65 | **32.02** | 9.3 / 29.9 / 61.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3618` (`v3`: 825 · `v4`: 1516 · `v5`: 1277)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,522,893.93` vs AEMO Baseline `A$1,272,507.30` (**+250,386.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,496,509.35` vs AEMO Baseline `A$1,246,229.10` (**+250,280.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,330.81` vs AEMO Baseline `A$45,295.23` (**-5,964.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,539,696.28` (`458.8 MWh`) vs AEMO Baseline `A$1,282,875.72` (`299.0 MWh`) (**+256,820.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.27 | 10.27 | -28.0% |
| QLD1 | 12.20 | 9.04 | -25.9% |
| SA1 | 33.47 | 27.55 | -17.7% |
| TAS1 | 16.61 | 12.76 | -23.2% |
| VIC1 | 18.53 | 13.36 | -27.9% |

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
