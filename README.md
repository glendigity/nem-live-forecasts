# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T19:40:00+11:00`
- **Published (Sydney):** `2026-12-14T19:32:09.300586+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `cdb1242196e1b0e5522cfbe948a285fdd3b9603b0a02e557ad01485bf21fa861`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1940.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 156.99 | **153.22** | 142.8 / 153.3 / 163.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 138.20 | **145.75** | 136.8 / 145.0 / 156.9 | +0.0 MW | +0.0 MW |
| **SA1** | 115.50 | **125.24** | 113.5 / 123.9 / 141.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 99.98 | **101.84** | 94.8 / 101.7 / 109.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 108.90 | **111.81** | 102.4 / 111.5 / 122.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1787` (`v3`: 825 · `v4`: 962)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$613,118.69` vs AEMO Baseline `A$432,141.39` (**+180,977.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$599,195.88` vs AEMO Baseline `A$418,227.10` (**+180,968.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,162.58` vs AEMO Baseline `A$23,004.51` (**-1,841.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$649,879.08` (`723.1 MWh`) vs AEMO Baseline `A$491,122.24` (`878.8 MWh`) (**+158,756.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.68 | 12.04 | -31.9% |
| QLD1 | 14.90 | 10.89 | -27.0% |
| SA1 | 26.80 | 19.00 | -29.1% |
| TAS1 | 14.85 | 12.02 | -19.1% |
| VIC1 | 17.04 | 13.34 | -21.7% |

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
