# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T23:50:00+11:00`
- **Published (Sydney):** `2026-12-13T23:42:44.978220+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `72ce172ab47125ee0b8dd1564132cbc019155a5ce11f49e9549506a65d24c500`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-2350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 142.62 | **155.97** | 138.6 / 154.0 / 179.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 117.55 | **131.70** | 118.7 / 130.7 / 147.7 | +0.0 MW | +0.0 MW |
| **SA1** | 122.46 | **134.50** | 121.1 / 133.3 / 151.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 104.73 | **107.31** | 89.2 / 106.4 / 128.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 119.65 | **125.70** | 114.6 / 125.3 / 138.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1557` (`v3`: 825 · `v4`: 732)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$601,735.24` vs AEMO Baseline `A$477,833.57` (**+123,901.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$589,409.09` vs AEMO Baseline `A$465,792.07` (**+123,617.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,241.87` vs AEMO Baseline `A$18,974.98` (**-1,733.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$588,197.91` (`346.0 MWh`) vs AEMO Baseline `A$458,601.91` (`281.3 MWh`) (**+129,596.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.21 | 11.38 | -19.9% |
| QLD1 | 14.63 | 10.96 | -25.1% |
| SA1 | 28.39 | 19.85 | -30.1% |
| TAS1 | 14.17 | 12.18 | -14.0% |
| VIC1 | 17.90 | 14.03 | -21.6% |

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
