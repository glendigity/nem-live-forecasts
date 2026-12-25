# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T08:50:00+11:00`
- **Published (Sydney):** `2026-12-26T08:42:45.516615+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `5dc6af79c29b87b89b415a2cfce8ab0786bc04ea94551aa7aa521519077901c9`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0850.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 2.93 | **9.99** | 1.1 / 8.8 / 22.6 | +0.0 MW | +0.0 MW |
| **QLD1** | -4.31 | **-6.37** | -10.1 / -6.3 / -3.0 | +0.0 MW | +0.0 MW |
| **SA1** | -9.11 | **-8.82** | -16.8 / -9.1 / -0.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.12 | **-7.61** | -19.2 / -7.1 / 2.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-10.63** | -17.2 / -10.2 / -5.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4676` (`v3`: 825 · `v4`: 1516 · `v5`: 2335)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,931,217.82` vs AEMO Baseline `A$1,610,028.57` (**+321,189.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,897,431.34` vs AEMO Baseline `A$1,577,394.75` (**+320,036.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,262.77` vs AEMO Baseline `A$54,390.34` (**-6,127.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,945,086.66` (`413.1 MWh`) vs AEMO Baseline `A$1,631,826.25` (`452.7 MWh`) (**+313,260.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.94 | 9.66 | -25.4% |
| QLD1 | 10.97 | 8.18 | -25.5% |
| SA1 | 29.74 | 24.69 | -17.0% |
| TAS1 | 19.30 | 13.56 | -29.7% |
| VIC1 | 24.00 | 17.20 | -28.3% |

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
