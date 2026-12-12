# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T12:20:00+11:00`
- **Published (Sydney):** `2026-12-12T12:12:10.498157+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `22ecef73d573b1cf3dd8d56db16ba3f15541190f561611f4736d3a5f57163d9a`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.51 | **73.92** | 59.4 / 74.0 / 88.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.41 | **82.71** | 70.0 / 83.3 / 93.8 | +0.0 MW | +0.0 MW |
| **SA1** | -5.22 | **-4.89** | -9.9 / -4.7 / -0.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.27 | **-7.09** | -11.2 / -7.1 / -2.8 | -100.0 MW | -100.0 MW |
| **VIC1** | -7.48 | **-7.25** | -13.6 / -6.9 / -2.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1143` (`v3`: 825 · `v4`: 318)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$418,398.55` vs AEMO Baseline `A$345,032.80` (**+73,365.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$409,287.46` vs AEMO Baseline `A$336,497.64` (**+72,789.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,105.04` vs AEMO Baseline `A$11,185.06` (**-1,080.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$419,871.32` (`268.9 MWh`) vs AEMO Baseline `A$338,503.36` (`165.2 MWh`) (**+81,367.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.29 | 11.48 | -13.6% |
| QLD1 | 14.21 | 10.99 | -22.6% |
| SA1 | 24.32 | 16.74 | -31.2% |
| TAS1 | 13.18 | 10.40 | -21.0% |
| VIC1 | 16.94 | 12.73 | -24.8% |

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
