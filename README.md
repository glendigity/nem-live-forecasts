# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T06:40:00+11:00`
- **Published (Sydney):** `2026-12-20T06:32:11.528215+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `f999910eaa7ba359ffde85867b591a22bdd1397c574bddcd19fbe09a226856b5`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **71.07** | 59.6 / 71.9 / 80.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 70.36 | **68.59** | 58.1 / 69.1 / 77.5 | +0.0 MW | +0.0 MW |
| **SA1** | 65.18 | **60.16** | 48.6 / 61.0 / 68.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 74.62 | **70.64** | 59.8 / 71.6 / 78.1 | +85.0 MW | +100.0 MW |
| **VIC1** | 70.48 | **62.80** | 52.1 / 63.7 / 70.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2992` (`v3`: 825 · `v4`: 1516 · `v5`: 651)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,307,651.29` vs AEMO Baseline `A$1,070,148.55` (**+237,502.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,286,163.90` vs AEMO Baseline `A$1,048,500.16` (**+237,663.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,316.33` vs AEMO Baseline `A$38,435.89` (**-5,119.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,288,907.20` (`71.6 MWh`) vs AEMO Baseline `A$1,075,386.79` (`338.5 MWh`) (**+213,520.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.44 | 10.92 | -29.3% |
| QLD1 | 13.33 | 9.85 | -26.1% |
| SA1 | 37.07 | 31.27 | -15.7% |
| TAS1 | 14.65 | 11.65 | -20.5% |
| VIC1 | 15.15 | 12.34 | -18.6% |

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
