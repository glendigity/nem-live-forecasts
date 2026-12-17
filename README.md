# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T01:00:00+11:00`
- **Published (Sydney):** `2026-12-18T00:52:16.164517+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `110b0770c47610717da2b3dd58568d9ed19ada1b60a3e4e54191f5a11582bdcf`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 115.93 | **121.14** | 105.3 / 120.3 / 139.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **115.19** | 101.8 / 114.5 / 130.4 | +0.0 MW | +0.0 MW |
| **SA1** | 91.57 | **88.71** | 68.0 / 89.3 / 107.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.06 | **61.70** | 40.9 / 62.9 / 78.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 75.89 | **24.11** | -4.4 / 21.2 / 63.2 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2369` (`v3`: 825 · `v4`: 1516 · `v5`: 28)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,167,965.84` vs AEMO Baseline `A$934,753.49` (**+233,212.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,150,462.89` vs AEMO Baseline `A$916,891.58` (**+233,571.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,321.61` vs AEMO Baseline `A$34,111.72` (**-4,790.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,147,872.50` (`282.7 MWh`) vs AEMO Baseline `A$945,228.97` (`488.8 MWh`) (**+202,643.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.43 | -31.5% |
| QLD1 | 14.66 | 10.71 | -26.9% |
| SA1 | 44.34 | 37.33 | -15.8% |
| TAS1 | 15.74 | 12.14 | -22.9% |
| VIC1 | 15.99 | 12.84 | -19.7% |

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
