# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T07:40:00+11:00`
- **Published (Sydney):** `2026-12-24T07:32:23.155848+11:00` (**`+157s`** before interval start)
- **SHA-256 Digest:** `ada70be01c21834a7d696c3e0bafb69c399f38a79625b8bb54910feb438c9aa9`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0740.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 60.73 | **55.90** | 43.6 / 56.0 / 68.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 52.00 | **50.56** | 38.1 / 50.5 / 63.1 | +0.0 MW | +0.0 MW |
| **SA1** | 20.96 | **18.43** | 6.4 / 18.7 / 29.6 | +100.0 MW | +0.0 MW |
| **TAS1** | 25.08 | **-5.23** | -25.9 / -6.1 / 18.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-7.09** | -11.9 / -7.2 / -2.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4118` (`v3`: 825 · `v4`: 1516 · `v5`: 1777)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,860,091.43` vs AEMO Baseline `A$1,561,256.53` (**+298,834.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,829,306.56` vs AEMO Baseline `A$1,530,907.92` (**+298,398.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,391.61` vs AEMO Baseline `A$51,532.04` (**-6,140.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,861,463.92` (`284.1 MWh`) vs AEMO Baseline `A$1,571,018.95` (`267.1 MWh`) (**+290,444.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.45 | 9.87 | -26.6% |
| QLD1 | 11.55 | 8.61 | -25.5% |
| SA1 | 32.76 | 27.07 | -17.4% |
| TAS1 | 19.55 | 13.80 | -29.4% |
| VIC1 | 25.50 | 18.28 | -28.3% |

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
