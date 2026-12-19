# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T19:15:00+11:00`
- **Published (Sydney):** `2026-12-19T19:07:14.088110+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `366c8b6a74b1125bd5817f124cb95ea4c62d5e57cb1d3f9fb2593a771b2400c9`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1915.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 90.02 | **84.51** | 75.3 / 85.1 / 92.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 84.25 | **85.62** | 77.8 / 85.6 / 93.5 | +0.0 MW | +0.0 MW |
| **SA1** | -5.22 | **14.01** | -9.0 / 9.2 / 52.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -4.46 | **-0.09** | -10.8 / -1.5 / 15.4 | -100.0 MW | -100.0 MW |
| **VIC1** | -5.00 | **-0.90** | -10.4 / -2.3 / 12.7 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2859` (`v3`: 825 · `v4`: 1516 · `v5`: 518)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,264,211.20` vs AEMO Baseline `A$1,035,474.11` (**+228,737.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,243,517.14` vs AEMO Baseline `A$1,014,417.38` (**+229,099.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,835.34` vs AEMO Baseline `A$37,791.17` (**-4,955.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,281,840.90` (`781.6 MWh`) vs AEMO Baseline `A$1,064,212.56` (`863.2 MWh`) (**+217,628.34**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.88 | 11.26 | -29.1% |
| QLD1 | 13.80 | 10.18 | -26.2% |
| SA1 | 38.46 | 32.46 | -15.6% |
| TAS1 | 14.94 | 11.92 | -20.2% |
| VIC1 | 15.23 | 12.52 | -17.8% |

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
