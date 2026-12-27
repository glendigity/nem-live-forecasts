# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T16:35:00+11:00`
- **Published (Sydney):** `2026-12-27T16:27:15.383913+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `25c8ba03db808b78b380855a555314dfdf76d0e78bfad5114acfe72b36b2739c`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1635.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 92.79 | **89.20** | 76.0 / 89.5 / 101.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **76.50** | 65.4 / 76.0 / 89.3 | +0.0 MW | +0.0 MW |
| **SA1** | -20.90 | **-16.80** | -23.6 / -18.4 / -4.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 14.04 | **15.34** | 6.8 / 13.6 / 30.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 13.43 | **14.72** | 7.9 / 13.9 / 24.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5020` (`v3`: 825 · `v4`: 1516 · `v5`: 2679)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,022,185.93` vs AEMO Baseline `A$1,675,307.65` (**+346,878.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,328.13` vs AEMO Baseline `A$1,640,339.61` (**+344,988.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,944.66` vs AEMO Baseline `A$56,391.88` (**-6,447.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,035,272.79` (`896.9 MWh`) vs AEMO Baseline `A$1,696,731.49` (`739.0 MWh`) (**+338,541.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.51 | 9.43 | -24.7% |
| QLD1 | 10.60 | 7.94 | -25.0% |
| SA1 | 28.23 | 23.41 | -17.1% |
| TAS1 | 19.18 | 13.28 | -30.8% |
| VIC1 | 22.84 | 16.43 | -28.1% |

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
