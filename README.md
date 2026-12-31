# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T01:15:00+11:00`
- **Published (Sydney):** `2027-01-01T01:07:11.373465+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `b32de03147341f73ea0c6ed566a8dca56469d425fc1f2781cc7bc2ee6b996cc2`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.60 | **92.51** | 85.7 / 92.6 / 98.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 91.51 | **94.73** | 88.3 / 94.5 / 101.8 | +0.0 MW | +0.0 MW |
| **SA1** | 94.09 | **93.18** | 84.3 / 93.2 / 101.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 95.56 | **93.47** | 86.1 / 93.9 / 99.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 94.35 | **93.08** | 85.6 / 93.2 / 100.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6209` (`v3`: 825 · `v4`: 1516 · `v5`: 3868)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,459,428.56` vs AEMO Baseline `A$2,043,489.53` (**+415,939.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,413,308.32` vs AEMO Baseline `A$2,000,262.66` (**+413,045.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,895.93` vs AEMO Baseline `A$70,753.75` (**-8,857.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,506,730.50` (`845.0 MWh`) vs AEMO Baseline `A$2,103,317.27` (`852.9 MWh`) (**+403,413.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.89 | 9.19 | -22.7% |
| QLD1 | 10.91 | 8.13 | -25.5% |
| SA1 | 26.55 | 21.59 | -18.7% |
| TAS1 | 19.50 | 13.56 | -30.5% |
| VIC1 | 22.66 | 16.29 | -28.1% |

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
