# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T05:35:00+11:00`
- **Published (Sydney):** `2026-12-12T05:27:09.250808+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `4cbbba442db6775ac2005d53778d5b3293b7f5acac46b264a7cdd42399f51bd8`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **169.78** | 153.5 / 169.1 / 188.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 164.19 | **179.10** | 163.0 / 177.7 / 199.3 | +0.0 MW | +0.0 MW |
| **SA1** | 138.00 | **145.36** | 126.6 / 144.2 / 167.4 | +0.0 MW | +100.0 MW |
| **TAS1** | 106.00 | **101.92** | 87.0 / 102.3 / 115.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 115.45 | **113.17** | 91.6 / 113.9 / 132.1 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1065` (`v3`: 825 · `v4`: 240)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$422,871.45` vs AEMO Baseline `A$318,775.50` (**+104,095.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$414,328.72` vs AEMO Baseline `A$310,588.19` (**+103,740.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,536.42` vs AEMO Baseline `A$10,548.54` (**-1,012.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$359,331.05` (`82.7 MWh`) vs AEMO Baseline `A$286,996.97` (`274.9 MWh`) (**+72,334.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.41 | 11.81 | -12.0% |
| QLD1 | 14.41 | 11.22 | -22.1% |
| SA1 | 24.89 | 16.73 | -32.8% |
| TAS1 | 13.50 | 10.58 | -21.7% |
| VIC1 | 17.43 | 13.09 | -24.9% |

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
