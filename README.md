# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T21:30:00+11:00`
- **Published (Sydney):** `2026-12-23T21:22:10.211624+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `af3919d3853d0245994b5614c4a31868d7027f7a9c26ecb5a1843224ddfa1444`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-2130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.78 | **73.83** | 67.1 / 73.6 / 81.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.11 | **93.71** | 86.1 / 93.5 / 101.9 | +0.0 MW | +0.0 MW |
| **SA1** | 24.45 | **23.43** | 18.2 / 23.5 / 28.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 101.10 | **1.59** | -23.2 / -0.2 / 36.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **-0.62** | -4.9 / -0.7 / 3.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3993` (`v3`: 825 · `v4`: 1516 · `v5`: 1652)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,133.69` vs AEMO Baseline `A$1,538,028.38` (**+294,105.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,801,925.56` vs AEMO Baseline `A$1,508,063.11` (**+293,862.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,903.11` vs AEMO Baseline `A$50,996.22` (**-6,093.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,857,189.53` (`747.3 MWh`) vs AEMO Baseline `A$1,567,029.35` (`649.5 MWh`) (**+290,160.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.71 | 10.07 | -26.5% |
| QLD1 | 11.77 | 8.75 | -25.6% |
| SA1 | 33.67 | 27.78 | -17.5% |
| TAS1 | 18.32 | 13.84 | -24.4% |
| VIC1 | 26.26 | 18.81 | -28.4% |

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
