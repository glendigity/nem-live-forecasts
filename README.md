# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T05:00:00+11:00`
- **Published (Sydney):** `2026-12-22T04:52:15.049478+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `9f70d9aecbb301c514b4c4754224d5696308a06731f34bfe8865e5f3e196b5ca`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 111.69 | **102.89** | 91.9 / 103.2 / 113.0 | +100.0 MW | +100.0 MW |
| **QLD1** | 93.83 | **93.85** | 84.9 / 93.7 / 103.1 | +0.0 MW | +0.0 MW |
| **SA1** | 47.17 | **42.78** | 32.6 / 42.9 / 52.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 12.25 | **8.07** | -1.3 / 7.6 / 18.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **6.44** | -0.5 / 6.4 / 13.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3529` (`v3`: 825 · `v4`: 1516 · `v5`: 1188)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,102.47` vs AEMO Baseline `A$1,240,275.12` (**+259,827.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,589.14` vs AEMO Baseline `A$1,214,921.50` (**+259,667.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,767.34` vs AEMO Baseline `A$44,764.21` (**-5,996.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,516,330.24` (`350.3 MWh`) vs AEMO Baseline `A$1,268,666.77` (`382.1 MWh`) (**+247,663.47**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.45 | 10.39 | -28.0% |
| QLD1 | 12.40 | 9.17 | -26.0% |
| SA1 | 34.08 | 28.07 | -17.6% |
| TAS1 | 16.29 | 12.50 | -23.2% |
| VIC1 | 17.76 | 13.10 | -26.2% |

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
