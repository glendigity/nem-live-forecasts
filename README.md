# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T04:20:00+11:00`
- **Published (Sydney):** `2026-12-19T04:12:11.515394+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `745c665611bbecb4417a591d3c83509bb74838b80169d227219c1d9401b3ce13`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0420.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.30 | **114.73** | 105.2 / 115.3 / 122.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **104.80** | 98.1 / 104.7 / 111.6 | +0.0 MW | +0.0 MW |
| **SA1** | 93.66 | **90.68** | 79.4 / 91.2 / 99.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.17 | **71.22** | 64.5 / 71.5 / 76.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 68.03 | **61.92** | 46.3 / 63.1 / 73.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2688` (`v3`: 825 · `v4`: 1516 · `v5`: 347)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,398.01` vs AEMO Baseline `A$1,015,360.82` (**+227,037.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,725.47` vs AEMO Baseline `A$995,496.56` (**+227,228.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,501.51` vs AEMO Baseline `A$36,493.48` (**-4,991.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,216,845.84` (`66.4 MWh`) vs AEMO Baseline `A$999,715.89` (`123.4 MWh`) (**+217,129.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.23 | 11.28 | -30.5% |
| QLD1 | 14.24 | 10.40 | -27.0% |
| SA1 | 40.40 | 33.90 | -16.1% |
| TAS1 | 15.34 | 11.97 | -21.9% |
| VIC1 | 15.56 | 12.53 | -19.5% |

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
