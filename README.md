# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T19:10:00+11:00`
- **Published (Sydney):** `2026-12-13T19:02:24.341002+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `a76e66cacce32f4a672019fc5c015e94c896676055ad1894288e304ea50a9548`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 242.01 | **232.21** | 209.3 / 233.0 / 253.4 | +100.0 MW | +0.0 MW |
| **QLD1** | 200.74 | **206.40** | 188.0 / 206.0 / 226.4 | +0.0 MW | +0.0 MW |
| **SA1** | 152.32 | **163.87** | 130.3 / 161.8 / 204.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.76 | **99.59** | 84.5 / 97.3 / 122.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 94.90 | **117.25** | 93.4 / 116.7 / 142.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1499` (`v3`: 825 · `v4`: 674)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$541,546.86` vs AEMO Baseline `A$418,179.13` (**+123,367.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$529,699.87` vs AEMO Baseline `A$406,789.59` (**+122,910.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,048.95` vs AEMO Baseline `A$18,780.97` (**-1,732.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$591,111.27` (`748.7 MWh`) vs AEMO Baseline `A$460,369.58` (`697.8 MWh`) (**+130,741.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.70 | 11.30 | -17.6% |
| QLD1 | 14.59 | 10.96 | -24.9% |
| SA1 | 28.70 | 20.03 | -30.2% |
| TAS1 | 14.19 | 12.22 | -13.9% |
| VIC1 | 17.79 | 14.09 | -20.8% |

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
