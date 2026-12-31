# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T06:40:00+11:00`
- **Published (Sydney):** `2027-01-01T06:32:11.072940+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `e6316da13ce7814db3da00f537b1e1f31c96df02df231ab5c40b5185fa7298c5`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.01 | **72.38** | 61.2 / 72.3 / 84.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **67.69** | 57.3 / 67.7 / 78.1 | +100.0 MW | +0.0 MW |
| **SA1** | 73.86 | **73.48** | 59.4 / 73.6 / 87.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 74.51 | **74.37** | 64.8 / 74.2 / 84.4 | +100.0 MW | +100.0 MW |
| **VIC1** | 73.33 | **72.01** | 59.6 / 72.3 / 83.8 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6266` (`v3`: 825 · `v4`: 1516 · `v5`: 3925)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,490,079.98` vs AEMO Baseline `A$2,060,849.05` (**+429,230.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,443,559.74` vs AEMO Baseline `A$2,017,380.52` (**+426,179.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,663.41` vs AEMO Baseline `A$71,614.55` (**-8,951.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,499,157.17` (`411.1 MWh`) vs AEMO Baseline `A$2,096,477.17` (`590.8 MWh`) (**+402,680.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.15 | -22.8% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.39 | 21.44 | -18.7% |
| TAS1 | 19.40 | 13.49 | -30.5% |
| VIC1 | 22.53 | 16.19 | -28.1% |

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
