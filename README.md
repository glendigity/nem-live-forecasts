# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T09:30:00+11:00`
- **Published (Sydney):** `2026-12-18T09:22:23.885234+11:00` (**`+157s`** before interval start)
- **SHA-256 Digest:** `f056c431027e8277aa0aaf16e9f2b2fa229922b79e427093b408e4465f1fba9a`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **86.68** | 76.0 / 85.3 / 101.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 74.51 | **76.66** | 68.8 / 76.1 / 86.2 | +0.0 MW | +0.0 MW |
| **SA1** | -15.46 | **-28.50** | -52.6 / -25.7 / -12.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -17.55 | **-21.55** | -34.6 / -21.0 / -10.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-17.02** | -25.1 / -17.1 / -8.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2467` (`v3`: 825 · `v4`: 1516 · `v5`: 126)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,042.14` vs AEMO Baseline `A$952,915.59` (**+224,126.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,158,943.13` vs AEMO Baseline `A$934,528.68` (**+224,414.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,977.90` vs AEMO Baseline `A$34,848.35` (**-4,870.45**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,176,864.75` (`87.7 MWh`) vs AEMO Baseline `A$959,931.69` (`153.5 MWh`) (**+216,933.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.48 | 11.30 | -31.4% |
| QLD1 | 14.37 | 10.56 | -26.6% |
| SA1 | 43.10 | 36.24 | -15.9% |
| TAS1 | 15.61 | 12.05 | -22.8% |
| VIC1 | 15.87 | 12.75 | -19.7% |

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
