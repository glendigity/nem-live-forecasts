# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T05:30:00+11:00`
- **Published (Sydney):** `2026-12-18T05:22:11.984872+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `ab8b9ef9c28802a0cdf78ec524d942f8f5b2002099265c48fb26e96673aad1e1`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0530.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 116.19 | **114.79** | 104.7 / 114.8 / 125.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 113.73 | **117.57** | 108.4 / 117.2 / 127.7 | +0.0 MW | +0.0 MW |
| **SA1** | 80.56 | **72.14** | 50.6 / 73.0 / 91.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 51.51 | **48.74** | 35.2 / 49.4 / 59.9 | +0.0 MW | +100.0 MW |
| **VIC1** | 10.60 | **15.37** | 1.8 / 12.9 / 36.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2422` (`v3`: 825 · `v4`: 1516 · `v5`: 81)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,697.92` vs AEMO Baseline `A$946,679.58` (**+231,018.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,905.38` vs AEMO Baseline `A$928,609.34` (**+231,296.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,742.30` vs AEMO Baseline `A$34,572.76` (**-4,830.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,163,357.18` (`186.0 MWh`) vs AEMO Baseline `A$950,277.57` (`396.6 MWh`) (**+213,079.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.64 | 11.39 | -31.5% |
| QLD1 | 14.55 | 10.68 | -26.6% |
| SA1 | 43.61 | 36.69 | -15.9% |
| TAS1 | 15.71 | 12.12 | -22.9% |
| VIC1 | 15.96 | 12.84 | -19.5% |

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
