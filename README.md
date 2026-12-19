# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T07:35:00+11:00`
- **Published (Sydney):** `2026-12-20T07:27:07.005610+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `1a31f8cbf470fbe75e2805ffa76f731955e5ccc7855665344a8eb41cd6870252`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0735.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **44.14** | 27.5 / 44.1 / 60.7 | -100.0 MW | +0.0 MW |
| **QLD1** | 47.43 | **37.73** | 16.0 / 37.5 / 59.9 | +0.0 MW | +0.0 MW |
| **SA1** | 26.57 | **2.17** | -19.2 / 3.4 / 19.5 | +0.0 MW | +100.0 MW |
| **TAS1** | 16.51 | **7.10** | -10.4 / 7.7 / 22.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **5.67** | -6.3 / 6.2 / 15.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2998` (`v3`: 825 · `v4`: 1516 · `v5`: 657)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,308,801.71` vs AEMO Baseline `A$1,073,961.81` (**+234,839.89**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,287,248.90` vs AEMO Baseline `A$1,052,238.42` (**+235,010.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,328.46` vs AEMO Baseline `A$38,459.20` (**-5,130.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,298,232.17` (`50.9 MWh`) vs AEMO Baseline `A$1,078,561.93` (`257.2 MWh`) (**+219,670.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.45 | 10.92 | -29.3% |
| QLD1 | 13.33 | 9.85 | -26.1% |
| SA1 | 37.02 | 31.22 | -15.7% |
| TAS1 | 14.64 | 11.64 | -20.5% |
| VIC1 | 15.15 | 12.33 | -18.6% |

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
