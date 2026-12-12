# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T09:35:00+11:00`
- **Published (Sydney):** `2026-12-13T09:27:12.657689+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `5cbf62fd12b89c1a0bdd082da7424c76afa1c7806c6bde715ea227b6acd067df`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **71.89** | 62.2 / 72.1 / 81.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 62.60 | **63.85** | 56.6 / 63.5 / 72.6 | +0.0 MW | +0.0 MW |
| **SA1** | 62.04 | **76.05** | 53.4 / 72.3 / 112.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.72 | **75.00** | 69.8 / 74.5 / 82.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 70.06 | **71.18** | 62.5 / 71.2 / 80.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1385` (`v3`: 825 · `v4`: 560)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$580,717.99` vs AEMO Baseline `A$468,670.89` (**+112,047.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$569,929.23` vs AEMO Baseline `A$458,388.96` (**+111,540.27**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,127.41` vs AEMO Baseline `A$16,611.35` (**-1,483.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$554,413.37` (`61.5 MWh`) vs AEMO Baseline `A$443,366.35` (`43.1 MWh`) (**+111,047.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.00 | 11.51 | -17.8% |
| QLD1 | 14.72 | 11.05 | -24.9% |
| SA1 | 27.64 | 19.96 | -27.8% |
| TAS1 | 14.20 | 12.19 | -14.2% |
| VIC1 | 18.00 | 14.21 | -21.0% |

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
