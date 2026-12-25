# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T04:10:00+11:00`
- **Published (Sydney):** `2026-12-26T04:02:24.492574+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `4a3a5b86db69edf708100631489ea0d2cfb5319f09d9f02cdd8c84a1f08eb328`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.00 | **86.41** | 77.0 / 86.6 / 95.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.46 | **88.22** | 79.6 / 88.1 / 96.9 | +0.0 MW | +0.0 MW |
| **SA1** | 32.70 | **33.14** | 25.8 / 32.9 / 41.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.06 | **-7.88** | -30.3 / -9.6 / 23.3 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.00 | **-1.00** | -4.8 / -1.0 / 2.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4618` (`v3`: 825 · `v4`: 1516 · `v5`: 2277)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,912,863.22` vs AEMO Baseline `A$1,601,167.84` (**+311,695.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,879,567.79` vs AEMO Baseline `A$1,568,917.35` (**+310,650.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,085.88` vs AEMO Baseline `A$54,215.47` (**-6,129.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,940,115.25` (`795.2 MWh`) vs AEMO Baseline `A$1,631,885.73` (`718.0 MWh`) (**+308,229.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.01 | 9.71 | -25.3% |
| QLD1 | 11.02 | 8.22 | -25.4% |
| SA1 | 30.07 | 24.96 | -17.0% |
| TAS1 | 19.24 | 13.63 | -29.1% |
| VIC1 | 24.29 | 17.39 | -28.4% |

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
