# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T23:30:00+11:00`
- **Published (Sydney):** `2026-12-13T23:22:10.601941+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `9b2a4aa9ab5713ffef570d394c1a97df85535b232969c57e52ef9144dc43855e`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-2330.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.87 | **161.19** | 146.2 / 160.2 / 179.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 136.85 | **142.61** | 130.7 / 142.1 / 156.2 | +0.0 MW | +0.0 MW |
| **SA1** | 135.04 | **137.64** | 124.7 / 137.5 / 151.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 117.96 | **114.78** | 101.1 / 115.3 / 126.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 134.17 | **130.04** | 116.8 / 130.5 / 141.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1551` (`v3`: 825 · `v4`: 726)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$596,110.35` vs AEMO Baseline `A$472,622.30` (**+123,488.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$583,841.28` vs AEMO Baseline `A$460,634.14` (**+123,207.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,216.86` vs AEMO Baseline `A$18,949.98` (**-1,733.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$590,424.44` (`391.2 MWh`) vs AEMO Baseline `A$461,788.93` (`322.5 MWh`) (**+128,635.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.23 | 11.41 | -19.8% |
| QLD1 | 14.66 | 10.98 | -25.1% |
| SA1 | 28.45 | 19.89 | -30.1% |
| TAS1 | 14.13 | 12.16 | -13.9% |
| VIC1 | 17.88 | 14.02 | -21.6% |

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
