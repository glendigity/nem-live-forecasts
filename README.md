# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T23:00:00+11:00`
- **Published (Sydney):** `2026-12-13T22:52:09.606018+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `8b9388ad4d2b0ae54120197bfb47c968f363bece7d1841fa5a9e709ca60164e0`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-2300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 169.03 | **160.63** | 140.1 / 160.1 / 182.8 | +100.0 MW | +100.0 MW |
| **QLD1** | 142.00 | **144.52** | 129.2 / 144.0 / 161.2 | +0.0 MW | +0.0 MW |
| **SA1** | 131.45 | **130.60** | 115.1 / 130.7 / 145.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 108.47 | **101.69** | 81.9 / 102.0 / 120.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 123.90 | **118.94** | 100.3 / 119.1 / 136.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1545` (`v3`: 825 · `v4`: 720)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$589,695.19` vs AEMO Baseline `A$461,625.48` (**+128,069.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$577,491.53` vs AEMO Baseline `A$449,728.98` (**+127,762.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,183.25` vs AEMO Baseline `A$18,916.64` (**-1,733.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$587,911.50` (`445.4 MWh`) vs AEMO Baseline `A$459,278.66` (`421.9 MWh`) (**+128,632.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.19 | 11.39 | -19.7% |
| QLD1 | 14.68 | 10.99 | -25.2% |
| SA1 | 28.51 | 19.91 | -30.2% |
| TAS1 | 14.12 | 12.14 | -14.0% |
| VIC1 | 17.86 | 14.00 | -21.6% |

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
