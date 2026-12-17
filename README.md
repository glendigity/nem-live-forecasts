# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T21:10:00+11:00`
- **Published (Sydney):** `2026-12-17T21:02:17.803373+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `bd1437fb87ccb409751a94de4baaba19ad3ceda49c2224b460a0aef0aedb571a`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 169.25 | **162.72** | 144.6 / 162.4 / 181.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 160.45 | **165.74** | 150.0 / 165.0 / 183.4 | +0.0 MW | +0.0 MW |
| **SA1** | 116.27 | **116.63** | 101.3 / 116.9 / 130.9 | +100.0 MW | +0.0 MW |
| **TAS1** | 86.64 | **88.09** | 80.5 / 87.9 / 96.4 | +100.0 MW | +0.0 MW |
| **VIC1** | 35.96 | **47.73** | 34.9 / 46.4 / 63.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2322` (`v3`: 825 · `v4`: 1497)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,141,945.39` vs AEMO Baseline `A$909,638.85` (**+232,306.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,124,725.35` vs AEMO Baseline `A$892,026.94` (**+232,698.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,928.94` vs AEMO Baseline `A$33,711.11` (**-4,782.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,151,948.51` (`539.4 MWh`) vs AEMO Baseline `A$952,494.85` (`693.1 MWh`) (**+199,453.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.72 | 11.46 | -31.4% |
| QLD1 | 14.75 | 10.75 | -27.1% |
| SA1 | 45.01 | 37.91 | -15.8% |
| TAS1 | 15.89 | 12.25 | -22.9% |
| VIC1 | 16.03 | 12.87 | -19.7% |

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
