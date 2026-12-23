# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T11:25:00+11:00`
- **Published (Sydney):** `2026-12-23T11:17:19.707839+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `7b87091f780c600b894a6491214f868a844394316ef36e5785d0405806376d01`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 76.71 | **78.75** | 67.8 / 78.0 / 92.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.10 | **69.37** | 59.5 / 69.1 / 80.0 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-8.28** | -13.4 / -8.1 / -3.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **-0.31** | -5.2 / -0.8 / 6.3 | -100.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-0.18** | -5.2 / -0.5 / 5.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3879` (`v3`: 825 · `v4`: 1516 · `v5`: 1538)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,895.57` vs AEMO Baseline `A$1,541,862.41` (**+280,033.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,792,340.42` vs AEMO Baseline `A$1,512,715.53` (**+279,624.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,389.77` vs AEMO Baseline `A$50,464.86` (**-6,075.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,843,364.08` (`496.5 MWh`) vs AEMO Baseline `A$1,556,759.81` (`195.9 MWh`) (**+286,604.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.74 | 10.00 | -27.2% |
| QLD1 | 11.80 | 8.77 | -25.7% |
| SA1 | 34.48 | 28.42 | -17.6% |
| TAS1 | 17.82 | 13.93 | -21.9% |
| VIC1 | 26.86 | 19.16 | -28.7% |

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
