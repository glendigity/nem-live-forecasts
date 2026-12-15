# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T12:35:00+11:00`
- **Published (Sydney):** `2026-12-15T12:27:11.662324+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `fb7130fcb01dfe13c148a46bf226d54c94fec9fc1d71ffa02f73fa1cddf59e7a`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **112.75** | 100.5 / 112.4 / 126.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 90.75 | **96.03** | 85.9 / 95.8 / 107.0 | +0.0 MW | +0.0 MW |
| **SA1** | 170.10 | **147.80** | 102.7 / 152.2 / 180.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-6.68** | -11.0 / -7.3 / 0.2 | -100.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-6.06** | -10.9 / -6.2 / -0.5 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1982` (`v3`: 825 · `v4`: 1157)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,056,609.24` vs AEMO Baseline `A$922,931.06` (**+133,678.18**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,041,627.45` vs AEMO Baseline `A$907,755.10` (**+133,872.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,906.88` vs AEMO Baseline `A$27,955.34` (**-4,048.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,064,610.37` (`494.2 MWh`) vs AEMO Baseline `A$916,367.81` (`246.1 MWh`) (**+148,242.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.70 | 11.48 | -31.3% |
| QLD1 | 13.85 | 10.29 | -25.7% |
| SA1 | 50.41 | 42.52 | -15.7% |
| TAS1 | 14.74 | 12.07 | -18.2% |
| VIC1 | 16.87 | 13.32 | -21.1% |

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
