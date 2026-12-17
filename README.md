# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T22:45:00+11:00`
- **Published (Sydney):** `2026-12-17T22:37:09.717366+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `39cc94ba0a07b268362be65eb7beea163da459a38a607adfbe3d7aaec93a2b62`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2245.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.60 | **153.88** | 141.4 / 154.3 / 165.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 141.74 | **142.03** | 132.3 / 141.9 / 152.0 | +0.0 MW | +0.0 MW |
| **SA1** | 117.17 | **112.86** | 98.9 / 113.6 / 123.8 | +100.0 MW | +100.0 MW |
| **TAS1** | 85.97 | **78.84** | 65.6 / 79.7 / 88.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 35.96 | **31.40** | 22.1 / 31.0 / 41.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2345` (`v3`: 825 · `v4`: 1516 · `v5`: 4)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,165,614.25` vs AEMO Baseline `A$927,399.50` (**+238,214.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,148,177.54` vs AEMO Baseline `A$909,637.59` (**+238,539.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,063.21` vs AEMO Baseline `A$33,858.00` (**-4,794.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,146,856.25` (`304.4 MWh`) vs AEMO Baseline `A$946,446.56` (`530.4 MWh`) (**+200,409.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.43 | -31.4% |
| QLD1 | 14.72 | 10.73 | -27.1% |
| SA1 | 44.66 | 37.62 | -15.8% |
| TAS1 | 15.82 | 12.20 | -22.9% |
| VIC1 | 16.01 | 12.86 | -19.7% |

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
