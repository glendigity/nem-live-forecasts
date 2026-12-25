# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T14:45:00+11:00`
- **Published (Sydney):** `2026-12-25T14:37:10.907938+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `5e57674b52e3d041551d33a98845c3e9ff9e7c108dcc54165f1133032f11e970`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1445.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.41 | **20.85** | 11.9 / 21.0 / 29.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -8.00 | **-12.20** | -17.1 / -11.7 / -8.9 | +0.0 MW | +0.0 MW |
| **SA1** | -30.01 | **-31.70** | -41.1 / -30.8 / -25.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -77.79 | **-52.42** | -74.1 / -53.9 / -27.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -167.03 | **-55.11** | -88.7 / -52.4 / -32.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4473` (`v3`: 825 · `v4`: 1516 · `v5`: 2132)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,143.61` vs AEMO Baseline `A$1,595,715.57` (**+310,428.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,314.85` vs AEMO Baseline `A$1,563,881.74` (**+309,433.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,266.98` vs AEMO Baseline `A$53,393.36` (**-6,126.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,788.73` (`615.8 MWh`) vs AEMO Baseline `A$1,617,297.05` (`501.0 MWh`) (**+304,491.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.81 | -25.4% |
| QLD1 | 11.21 | 8.36 | -25.4% |
| SA1 | 30.92 | 25.65 | -17.0% |
| TAS1 | 19.46 | 13.75 | -29.3% |
| VIC1 | 24.84 | 17.80 | -28.3% |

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
