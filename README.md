# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T17:30:00+11:00`
- **Published (Sydney):** `2026-12-24T17:22:37.244585+11:00` (**`+143s`** before interval start)
- **SHA-256 Digest:** `943bd62d4b45e46a8d068b69d9081448dbd8e83a7e122cd8ffaa0e89db98c9d3`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.52 | **86.28** | 72.3 / 85.3 / 103.1 | +100.0 MW | +0.0 MW |
| **QLD1** | 65.48 | **86.31** | 71.1 / 84.8 / 106.1 | +0.0 MW | +0.0 MW |
| **SA1** | -9.13 | **-8.44** | -14.2 / -8.3 / -3.4 | -100.0 MW | -100.0 MW |
| **TAS1** | -16.18 | **-39.83** | -63.2 / -38.5 / -20.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-39.31** | -62.0 / -36.8 / -23.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4226` (`v3`: 825 · `v4`: 1516 · `v5`: 1885)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,868,639.93` vs AEMO Baseline `A$1,574,439.12` (**+294,200.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,837,045.00` vs AEMO Baseline `A$1,543,655.79` (**+293,389.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,098.78` vs AEMO Baseline `A$52,246.25` (**-6,147.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,890,038.43` (`699.0 MWh`) vs AEMO Baseline `A$1,585,542.78` (`435.5 MWh`) (**+304,495.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.49 | 9.96 | -26.2% |
| QLD1 | 11.58 | 8.62 | -25.6% |
| SA1 | 32.35 | 26.78 | -17.2% |
| TAS1 | 19.42 | 13.76 | -29.2% |
| VIC1 | 25.19 | 18.10 | -28.2% |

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
