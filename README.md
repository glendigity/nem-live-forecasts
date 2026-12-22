# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T08:10:00+11:00`
- **Published (Sydney):** `2026-12-23T08:03:33.258842+11:00` (**`+87s`** before interval start)
- **SHA-256 Digest:** `0132495bb8220079fdd15a2884e0cc0c2dd33c4961c454e9e0773430780cde0b`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **55.62** | 46.0 / 55.1 / 67.2 | -100.0 MW | +0.0 MW |
| **QLD1** | 51.65 | **56.13** | 47.1 / 55.6 / 66.9 | +0.0 MW | +0.0 MW |
| **SA1** | -5.22 | **-6.99** | -12.6 / -6.8 / -2.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.17 | **23.15** | 14.1 / 22.8 / 33.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **16.23** | 9.7 / 15.6 / 24.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3843` (`v3`: 825 · `v4`: 1516 · `v5`: 1502)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,829,231.37` vs AEMO Baseline `A$1,542,534.92` (**+286,696.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,800,179.60` vs AEMO Baseline `A$1,513,633.88` (**+286,545.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,186.20` vs AEMO Baseline `A$50,264.90` (**-6,078.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,837,591.97` (`194.6 MWh`) vs AEMO Baseline `A$1,553,762.74` (`94.7 MWh`) (**+283,829.23**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.80 | 10.02 | -27.4% |
| QLD1 | 11.84 | 8.80 | -25.7% |
| SA1 | 34.75 | 28.65 | -17.6% |
| TAS1 | 17.70 | 13.88 | -21.6% |
| VIC1 | 27.02 | 19.25 | -28.7% |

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
