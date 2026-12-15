# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T13:25:00+11:00`
- **Published (Sydney):** `2026-12-15T13:17:11.669613+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `e4656c689a5da7a57287b24eea3e358ba8efaa31826c505de8792fd73156381c`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.24 | **113.28** | 100.6 / 113.1 / 127.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 98.41 | **102.29** | 92.2 / 101.8 / 114.2 | +0.0 MW | +0.0 MW |
| **SA1** | 170.10 | **163.05** | 127.2 / 166.1 / 189.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 15.05 | **11.42** | -0.7 / 12.6 / 19.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -23.03 | **-10.10** | -19.5 / -11.1 / 2.4 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1986` (`v3`: 825 · `v4`: 1161)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,056,887.86` vs AEMO Baseline `A$922,931.06` (**+133,956.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,041,856.07` vs AEMO Baseline `A$907,755.10` (**+134,100.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,941.17` vs AEMO Baseline `A$27,983.12` (**-4,041.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,064,744.54` (`540.3 MWh`) vs AEMO Baseline `A$915,500.77` (`246.1 MWh`) (**+149,243.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.46 | -31.3% |
| QLD1 | 13.84 | 10.27 | -25.8% |
| SA1 | 50.36 | 42.49 | -15.6% |
| TAS1 | 14.73 | 12.06 | -18.1% |
| VIC1 | 16.85 | 13.30 | -21.1% |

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
