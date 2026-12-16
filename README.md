# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T20:05:00+11:00`
- **Published (Sydney):** `2026-12-16T19:57:12.641132+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `902f83a6dc376d5a5f9d0284834e2e4a172ed936b3e716f6a02abf630af32d0b`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.87 | **151.44** | 137.8 / 151.8 / 164.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 162.56 | **167.79** | 155.2 / 167.2 / 181.9 | +0.0 MW | +0.0 MW |
| **SA1** | 205.01 | **213.86** | 191.9 / 211.8 / 242.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 159.51 | **154.14** | 135.7 / 154.7 / 171.0 | +100.0 MW | +0.0 MW |
| **VIC1** | 179.63 | **177.21** | 160.9 / 176.6 / 195.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2029` (`v3`: 825 · `v4`: 1204)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,071,881.73` vs AEMO Baseline `A$903,988.91` (**+167,892.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,056,416.84` vs AEMO Baseline `A$888,360.87` (**+168,055.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,219.55` vs AEMO Baseline `A$28,407.34` (**-4,187.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,086,824.22` (`571.7 MWh`) vs AEMO Baseline `A$900,159.08` (`424.6 MWh`) (**+186,665.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.54 | 11.47 | -30.7% |
| QLD1 | 14.12 | 10.32 | -26.9% |
| SA1 | 49.70 | 41.98 | -15.5% |
| TAS1 | 14.79 | 12.10 | -18.2% |
| VIC1 | 16.75 | 13.18 | -21.3% |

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
