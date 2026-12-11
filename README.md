# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T04:50:00+11:00`
- **Published (Sydney):** `2026-12-12T04:42:16.802054+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `5d218ee3957a1e9eb0ba2b3dc2b4a9a363a3195c1af7123c43ebe5c9e016e065`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0450.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **159.83** | 147.8 / 160.0 / 171.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 157.45 | **164.89** | 153.6 / 164.4 / 177.5 | +0.0 MW | +0.0 MW |
| **SA1** | 146.38 | **152.15** | 138.0 / 151.7 / 167.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 119.81 | **119.73** | 110.3 / 119.9 / 128.6 | +100.0 MW | +0.0 MW |
| **VIC1** | 130.50 | **130.10** | 117.5 / 130.4 / 141.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1059` (`v3`: 825 · `v4`: 234)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$419,452.36` vs AEMO Baseline `A$315,102.53` (**+104,349.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$410,934.64` vs AEMO Baseline `A$306,940.21` (**+103,994.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,497.85` vs AEMO Baseline `A$10,498.46` (**-1,000.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$358,588.44` (`109.9 MWh`) vs AEMO Baseline `A$286,799.89` (`302.1 MWh`) (**+71,788.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.40 | 11.78 | -12.0% |
| QLD1 | 14.33 | 11.18 | -22.0% |
| SA1 | 24.88 | 16.75 | -32.7% |
| TAS1 | 13.50 | 10.58 | -21.6% |
| VIC1 | 17.45 | 13.10 | -24.9% |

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
