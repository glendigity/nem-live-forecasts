# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T13:45:00+11:00`
- **Published (Sydney):** `2026-12-26T13:37:33.819364+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `6be55c63c61148ce4dea4840a519e44cbb3f9d89284517382218d0b7d95b469d`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1345.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -11.10 | **-10.01** | -14.0 / -10.1 / -5.8 | +0.0 MW | +0.0 MW |
| **QLD1** | -10.32 | **-11.10** | -14.4 / -11.0 / -8.0 | +0.0 MW | +0.0 MW |
| **SA1** | -9.11 | **-10.39** | -16.3 / -10.0 / -6.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.07 | **-2.22** | -28.5 / -4.8 / 35.9 | +0.0 MW | +100.0 MW |
| **VIC1** | -10.01 | **-10.98** | -16.5 / -10.7 / -6.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4723` (`v3`: 825 · `v4`: 1516 · `v5`: 2382)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,933,740.59` vs AEMO Baseline `A$1,612,834.30` (**+320,906.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,723.28` vs AEMO Baseline `A$1,580,067.14` (**+319,656.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,438.29` vs AEMO Baseline `A$54,587.89` (**-6,149.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,948,165.31` (`480.4 MWh`) vs AEMO Baseline `A$1,634,660.78` (`458.5 MWh`) (**+313,504.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.86 | 9.62 | -25.2% |
| QLD1 | 10.87 | 8.11 | -25.4% |
| SA1 | 29.51 | 24.49 | -17.0% |
| TAS1 | 19.53 | 13.56 | -30.6% |
| VIC1 | 23.85 | 17.11 | -28.3% |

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
