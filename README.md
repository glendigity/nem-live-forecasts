# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T16:35:00+11:00`
- **Published (Sydney):** `2026-12-13T16:27:28.652051+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `087a57743e8d6918514be61e4883e5786872e9aa835952b3b25800d2042990b3`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1635.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.38 | **113.29** | 96.9 / 112.2 / 133.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 79.36 | **96.36** | 79.7 / 95.1 / 117.4 | +0.0 MW | -100.0 MW |
| **SA1** | 112.14 | **134.37** | 106.7 / 129.3 / 180.1 | +0.0 MW | -100.0 MW |
| **TAS1** | 81.11 | **94.58** | 77.2 / 92.7 / 118.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 91.87 | **100.75** | 86.2 / 99.7 / 119.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1469` (`v3`: 825 · `v4`: 644)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$547,567.13` vs AEMO Baseline `A$444,613.63` (**+102,953.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$536,017.96` vs AEMO Baseline `A$433,715.75` (**+102,302.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$16,356.76` vs AEMO Baseline `A$18,053.00` (**-1,696.23**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$568,477.19` (`624.6 MWh`) vs AEMO Baseline `A$435,298.77` (`428.4 MWh`) (**+133,178.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.70 | 11.27 | -17.8% |
| QLD1 | 14.55 | 10.93 | -24.9% |
| SA1 | 28.82 | 20.09 | -30.3% |
| TAS1 | 14.08 | 12.19 | -13.4% |
| VIC1 | 17.53 | 13.92 | -20.6% |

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
