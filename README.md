# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T05:00:00+11:00`
- **Published (Sydney):** `2026-12-30T04:52:08.621476+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `627633d0a58c4d0ceea124ea9e6f8e5eed3637bdb4741d175c906b701d95f947`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.42 | **111.86** | 103.9 / 112.0 / 119.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 110.13 | **111.37** | 103.2 / 110.9 / 120.9 | +0.0 MW | +0.0 MW |
| **SA1** | 43.13 | **41.73** | 34.5 / 41.6 / 49.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **38.98** | 8.2 / 40.7 / 66.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **0.17** | -3.6 / -0.1 / 4.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5708` (`v3`: 825 · `v4`: 1516 · `v5`: 3367)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,338,148.30` vs AEMO Baseline `A$1,944,835.58` (**+393,312.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,468.21` vs AEMO Baseline `A$1,904,751.10` (**+390,717.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,273.46` vs AEMO Baseline `A$64,807.45` (**-8,533.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,323,741.47` (`265.3 MWh`) vs AEMO Baseline `A$1,943,362.21` (`284.8 MWh`) (**+380,379.25**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.15 | 9.27 | -23.7% |
| QLD1 | 10.80 | 8.10 | -25.0% |
| SA1 | 27.46 | 22.18 | -19.2% |
| TAS1 | 19.88 | 13.71 | -31.0% |
| VIC1 | 23.93 | 17.19 | -28.2% |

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
