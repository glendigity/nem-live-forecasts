# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T20:40:00+11:00`
- **Published (Sydney):** `2026-12-22T20:32:23.573507+11:00` (**`+157s`** before interval start)
- **SHA-256 Digest:** `38fac59b9635091ceb8d3325303688dbafdd96d38e56ec633e2d889f9a0344b3`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-2040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **127.12** | 113.2 / 127.8 / 139.1 | +100.0 MW | +100.0 MW |
| **QLD1** | 119.30 | **117.84** | 108.6 / 118.0 / 126.5 | +100.0 MW | +0.0 MW |
| **SA1** | 129.00 | **124.53** | 92.8 / 124.5 / 156.3 | +100.0 MW | +0.0 MW |
| **TAS1** | 9.18 | **82.90** | 36.2 / 84.3 / 123.1 | +100.0 MW | -100.0 MW |
| **VIC1** | 9.68 | **147.41** | 70.5 / 142.9 / 219.7 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3703` (`v3`: 825 · `v4`: 1516 · `v5`: 1362)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,743,225.16` vs AEMO Baseline `A$1,463,512.80` (**+279,712.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,715,319.26` vs AEMO Baseline `A$1,435,673.66` (**+279,645.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,640.98` vs AEMO Baseline `A$48,623.58` (**-5,982.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,780,593.08` (`701.7 MWh`) vs AEMO Baseline `A$1,495,126.90` (`594.3 MWh`) (**+285,466.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.08 | 10.22 | -27.5% |
| QLD1 | 12.05 | 8.95 | -25.7% |
| SA1 | 35.41 | 29.14 | -17.7% |
| TAS1 | 17.90 | 13.97 | -22.0% |
| VIC1 | 26.77 | 19.24 | -28.1% |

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
