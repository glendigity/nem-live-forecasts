# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T20:30:00+11:00`
- **Published (Sydney):** `2026-12-14T20:22:10.230921+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `92834fd93243934a72ae0a91a5b2ce5ef75fced32396e1656c439acd95ecc7d7`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-2030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 160.87 | **156.51** | 145.6 / 156.6 / 167.4 | +0.0 MW | +100.0 MW |
| **QLD1** | 139.50 | **146.52** | 137.4 / 146.0 / 157.2 | +0.0 MW | +100.0 MW |
| **SA1** | 142.47 | **154.77** | 138.1 / 153.4 / 175.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 98.53 | **103.94** | 97.1 / 103.0 / 114.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 108.68 | **115.71** | 106.2 / 114.7 / 128.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1793` (`v3`: 825 · `v4`: 968)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$616,137.81` vs AEMO Baseline `A$430,377.11` (**+185,760.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$602,190.00` vs AEMO Baseline `A$416,446.16` (**+185,743.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,184.41` vs AEMO Baseline `A$23,023.46` (**-1,839.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$648,234.75` (`696.0 MWh`) vs AEMO Baseline `A$490,666.13` (`894.2 MWh`) (**+157,568.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.67 | 12.03 | -31.9% |
| QLD1 | 14.87 | 10.87 | -26.9% |
| SA1 | 26.76 | 18.96 | -29.2% |
| TAS1 | 14.82 | 12.01 | -19.0% |
| VIC1 | 17.01 | 13.32 | -21.7% |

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
