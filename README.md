# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T15:55:00+11:00`
- **Published (Sydney):** `2026-12-12T15:47:14.639986+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `25efcf940399dd4f05813ef8f9e8da0459d20ea1fbf345e7cc98ffa9c24f7ca5`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.92 | **110.24** | 91.5 / 111.3 / 125.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 103.92 | **109.07** | 95.9 / 108.6 / 124.0 | +0.0 MW | -100.0 MW |
| **SA1** | 170.70 | **185.75** | 124.6 / 186.5 / 246.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 26.38 | **60.06** | 20.8 / 63.3 / 89.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 24.11 | **49.31** | 12.4 / 48.5 / 87.4 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1181` (`v3`: 825 · `v4`: 356)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$405,395.35` vs AEMO Baseline `A$339,462.26` (**+65,933.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$395,744.83` vs AEMO Baseline `A$330,375.02` (**+65,369.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,406.93` vs AEMO Baseline `A$11,481.29` (**-1,074.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$409,162.36` (`721.1 MWh`) vs AEMO Baseline `A$327,947.42` (`553.0 MWh`) (**+81,214.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.19 | 11.32 | -14.2% |
| QLD1 | 14.02 | 10.89 | -22.4% |
| SA1 | 24.94 | 17.33 | -30.5% |
| TAS1 | 13.02 | 10.25 | -21.3% |
| VIC1 | 16.65 | 12.48 | -25.0% |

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
