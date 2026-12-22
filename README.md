# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T06:55:00+11:00`
- **Published (Sydney):** `2026-12-23T06:47:12.171142+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `ad62f77418f4fcb1cda87dca928653ca6e51456b7b53d8ceac5b7520106f7635`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.22 | **68.98** | 59.7 / 69.0 / 78.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 74.35 | **74.24** | 64.6 / 74.3 / 83.7 | +0.0 MW | +0.0 MW |
| **SA1** | 29.56 | **27.74** | 17.3 / 28.0 / 37.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 11.75 | **12.76** | 7.0 / 11.9 / 21.4 | -100.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **13.18** | 5.2 / 12.1 / 24.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3825` (`v3`: 825 · `v4`: 1516 · `v5`: 1484)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,890.25` vs AEMO Baseline `A$1,542,599.74` (**+292,290.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,806,031.21` vs AEMO Baseline `A$1,513,780.79` (**+292,250.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,075.95` vs AEMO Baseline `A$50,158.91` (**-6,082.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,823,778.87` (`19.0 MWh`) vs AEMO Baseline `A$1,540,258.04` (`50.0 MWh`) (**+283,520.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.81 | 10.03 | -27.4% |
| QLD1 | 11.86 | 8.80 | -25.8% |
| SA1 | 34.88 | 28.75 | -17.6% |
| TAS1 | 17.73 | 13.90 | -21.6% |
| VIC1 | 27.11 | 19.31 | -28.8% |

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
