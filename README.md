# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T06:05:00+11:00`
- **Published (Sydney):** `2026-12-17T05:57:15.284179+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `4ef85f36e6c593c87670caab623cb3ce7dc338560605f174657065e97efb5624`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **120.11** | 109.0 / 120.1 / 131.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 106.06 | **110.86** | 101.8 / 110.7 / 120.4 | +0.0 MW | +100.0 MW |
| **SA1** | 84.97 | **87.92** | 77.6 / 87.3 / 100.3 | +0.0 MW | -100.0 MW |
| **TAS1** | 55.06 | **54.74** | 49.8 / 54.6 / 60.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **17.16** | 12.6 / 16.6 / 23.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2145` (`v3`: 825 · `v4`: 1320)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,113,257.06` vs AEMO Baseline `A$900,825.05` (**+212,432.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,097,236.53` vs AEMO Baseline `A$884,578.45` (**+212,658.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,285.10` vs AEMO Baseline `A$30,863.58` (**-4,578.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,116,762.41` (`454.0 MWh`) vs AEMO Baseline `A$927,062.37` (`673.4 MWh`) (**+189,700.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.15 | 11.19 | -30.7% |
| QLD1 | 13.67 | 10.06 | -26.4% |
| SA1 | 47.94 | 40.36 | -15.8% |
| TAS1 | 14.68 | 12.20 | -16.9% |
| VIC1 | 16.82 | 13.48 | -19.9% |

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
