# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T00:45:00+11:00`
- **Published (Sydney):** `2026-12-14T00:37:10.960892+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `f3ae9dd04cf07dde011d934849e4b5c19995b7b806a0904d508d334dc0e93a11`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0045.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 194.44 | **169.32** | 150.9 / 170.0 / 185.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 152.35 | **143.17** | 129.2 / 143.5 / 155.9 | +0.0 MW | +0.0 MW |
| **SA1** | 166.34 | **152.60** | 133.4 / 152.9 / 170.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 142.46 | **122.50** | 102.1 / 123.4 / 140.3 | +100.0 MW | +0.0 MW |
| **VIC1** | 161.86 | **145.59** | 128.2 / 146.3 / 160.6 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1569` (`v3`: 825 · `v4`: 744)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$602,394.57` vs AEMO Baseline `A$478,492.90` (**+123,901.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$590,051.75` vs AEMO Baseline `A$466,434.74` (**+123,617.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,335.50` vs AEMO Baseline `A$19,068.61` (**-1,733.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$585,948.92` (`344.6 MWh`) vs AEMO Baseline `A$455,495.79` (`280.0 MWh`) (**+130,453.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.21 | 11.37 | -20.0% |
| QLD1 | 14.61 | 10.93 | -25.2% |
| SA1 | 28.28 | 19.75 | -30.1% |
| TAS1 | 14.18 | 12.17 | -14.1% |
| VIC1 | 17.86 | 13.98 | -21.7% |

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
