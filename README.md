# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T07:55:00+11:00`
- **Published (Sydney):** `2026-12-17T07:47:10.301098+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `8efcb5cd7c83d273aa14348037dc56c2fd919167c5067d9ac049b49d132f9d81`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **69.92** | 60.1 / 70.1 / 79.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 67.04 | **67.47** | 58.5 / 67.4 / 76.4 | +0.0 MW | +0.0 MW |
| **SA1** | 98.00 | **88.37** | 57.4 / 89.2 / 116.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.45 | **10.25** | -5.1 / 9.9 / 27.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-0.60** | -5.2 / -0.6 / 3.9 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2169` (`v3`: 825 · `v4`: 1344)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,112,587.71` vs AEMO Baseline `A$914,995.22` (**+197,592.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,096,517.18` vs AEMO Baseline `A$898,456.96` (**+198,060.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,444.54` vs AEMO Baseline `A$31,017.20` (**-4,572.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,119,914.36` (`483.4 MWh`) vs AEMO Baseline `A$923,995.75` (`524.2 MWh`) (**+195,918.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.14 | 11.16 | -30.9% |
| QLD1 | 13.61 | 10.02 | -26.4% |
| SA1 | 47.49 | 39.98 | -15.8% |
| TAS1 | 14.61 | 12.16 | -16.8% |
| VIC1 | 16.69 | 13.40 | -19.7% |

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
