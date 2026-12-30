# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T06:55:00+11:00`
- **Published (Sydney):** `2026-12-31T06:47:05.321278+11:00` (**`+175s`** before interval start)
- **SHA-256 Digest:** `97b469c888fcbb443c7ab1f3cd58056d524f29b8f7fc03507f00cdaf3b5edba2`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **98.49** | 88.4 / 98.6 / 108.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 91.33 | **90.61** | 81.6 / 90.5 / 100.0 | +0.0 MW | +0.0 MW |
| **SA1** | 102.36 | **99.50** | 87.0 / 99.8 / 110.9 | +100.0 MW | +0.0 MW |
| **TAS1** | 100.00 | **93.71** | 82.0 / 94.4 / 102.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 100.42 | **95.35** | 84.8 / 95.5 / 105.2 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6006` (`v3`: 825 · `v4`: 1516 · `v5`: 3665)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,401,236.98` vs AEMO Baseline `A$1,993,398.39` (**+407,838.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,356,724.28` vs AEMO Baseline `A$1,951,795.21` (**+404,929.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,705.21` vs AEMO Baseline `A$69,506.03` (**-8,800.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,125.74` (`301.5 MWh`) vs AEMO Baseline `A$2,002,659.20` (`314.1 MWh`) (**+395,466.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.05 | 9.25 | -23.2% |
| QLD1 | 10.98 | 8.15 | -25.7% |
| SA1 | 26.76 | 21.63 | -19.2% |
| TAS1 | 19.78 | 13.57 | -31.4% |
| VIC1 | 23.12 | 16.61 | -28.2% |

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
