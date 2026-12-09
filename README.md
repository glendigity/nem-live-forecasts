# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T15:50:00+11:00`
- **Published (Sydney):** `2026-12-09T15:43:02.886530+11:00` (**`+118s`** before interval start)
- **SHA-256 Digest:** `98b05d06b64e94d123b9ee0d5cf904e0f15f1cf912d09b50a4a33282dfd904f1`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1550.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.21 | **21.89** | 2.5 / 21.8 / 42.3 | +0.0 MW | -100.0 MW |
| **QLD1** | 70.75 | **74.07** | 64.1 / 73.5 / 86.1 | +0.0 MW | -100.0 MW |
| **SA1** | -51.40 | **-48.98** | -67.6 / -46.9 / -36.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.04 | **0.76** | -4.4 / 1.0 / 4.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -55.86 | **-52.10** | -62.9 / -51.5 / -43.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `330`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$120,554.77` vs AEMO Baseline `A$100,443.64` (**+20,111.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$117,649.56` vs AEMO Baseline `A$97,963.99` (**+19,685.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,553.85` vs AEMO Baseline `A$2,924.10` (**-370.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$122,753.50` (`720.0 MWh`) vs AEMO Baseline `A$99,006.72` (`718.2 MWh`) (**+23,746.78**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.73 | 9.11 | -6.4% |
| QLD1 | 9.49 | 7.55 | -20.4% |
| SA1 | 17.15 | 12.48 | -27.2% |
| TAS1 | 15.50 | 11.98 | -22.7% |
| VIC1 | 13.95 | 9.82 | -29.6% |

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
