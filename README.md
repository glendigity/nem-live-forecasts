# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T09:10:00+11:00`
- **Published (Sydney):** `2026-12-29T09:02:11.084789+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `f2e4e5502eed4078aabbf1cab329745b44d2248dc3ce6edc27b49582ddcdf776`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.16 | **84.02** | 74.6 / 83.5 / 95.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.88 | **79.26** | 70.8 / 78.8 / 89.4 | +0.0 MW | +0.0 MW |
| **SA1** | -1.14 | **42.67** | -11.3 / 37.4 / 113.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.29 | **-2.59** | -9.0 / -3.7 / 7.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -5.00 | **-4.50** | -11.3 / -4.8 / 3.3 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5486` (`v3`: 825 · `v4`: 1516 · `v5`: 3145)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,854.04` vs AEMO Baseline `A$1,816,077.76` (**+374,776.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,675.34` vs AEMO Baseline `A$1,778,428.85` (**+372,246.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,439.92` vs AEMO Baseline `A$59,716.69` (**-7,276.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,189,037.12` (`298.5 MWh`) vs AEMO Baseline `A$1,825,687.10` (`249.5 MWh`) (**+363,350.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.25 | 9.29 | -24.1% |
| QLD1 | 10.45 | 7.90 | -24.4% |
| SA1 | 27.69 | 22.37 | -19.2% |
| TAS1 | 18.81 | 13.04 | -30.7% |
| VIC1 | 21.97 | 15.84 | -27.9% |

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
