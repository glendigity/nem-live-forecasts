# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T18:40:00+11:00`
- **Published (Sydney):** `2026-12-13T18:32:28.531341+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `efb8fb5939782c9052af972916899e9f19b2aeaa8a9c3fe08669ef22185885c7`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 189.79 | **195.18** | 174.7 / 194.4 / 218.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 160.45 | **176.00** | 157.8 / 174.7 / 198.2 | +0.0 MW | +0.0 MW |
| **SA1** | 195.23 | **184.37** | 140.5 / 185.6 / 225.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 89.71 | **96.05** | 82.5 / 95.2 / 112.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.20 | **105.82** | 87.1 / 105.4 / 125.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1493` (`v3`: 825 · `v4`: 668)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$535,962.30` vs AEMO Baseline `A$413,920.19` (**+122,042.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$524,158.45` vs AEMO Baseline `A$402,597.31` (**+121,561.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,019.63` vs AEMO Baseline `A$18,716.54` (**-1,696.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$586,118.46` (`792.5 MWh`) vs AEMO Baseline `A$457,243.02` (`736.7 MWh`) (**+128,875.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.67 | 11.29 | -17.4% |
| QLD1 | 14.59 | 10.96 | -24.9% |
| SA1 | 28.72 | 20.06 | -30.2% |
| TAS1 | 14.14 | 12.20 | -13.7% |
| VIC1 | 17.72 | 14.06 | -20.6% |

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
