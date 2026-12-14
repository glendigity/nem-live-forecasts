# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T16:20:00+11:00`
- **Published (Sydney):** `2026-12-14T16:13:27.670718+11:00` (**`+93s`** before interval start)
- **SHA-256 Digest:** `2ec8195cea9cd5404f9bef6ac2f2ef90f27652b6db46ba6a25abe935c2d84135`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1620.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 618.62 | **261.38** | 141.4 / 251.9 / 437.4 | +100.0 MW | +100.0 MW |
| **QLD1** | 78.51 | **124.21** | 79.2 / 115.1 / 197.9 | +0.0 MW | -100.0 MW |
| **SA1** | 254.48 | **212.56** | 122.6 / 223.0 / 274.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.08 | **36.77** | 1.9 / 36.3 / 74.9 | +0.0 MW | +100.0 MW |
| **VIC1** | 20.03 | **24.20** | 14.3 / 23.3 / 37.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1745` (`v3`: 825 · `v4`: 920)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$622,074.69` vs AEMO Baseline `A$476,272.16` (**+145,802.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$608,442.83` vs AEMO Baseline `A$462,899.53` (**+145,543.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,466.27` vs AEMO Baseline `A$22,321.36` (**-1,855.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$617,822.31` (`622.1 MWh`) vs AEMO Baseline `A$476,581.46` (`513.2 MWh`) (**+141,240.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.06 | 11.65 | -27.4% |
| QLD1 | 14.51 | 10.81 | -25.5% |
| SA1 | 27.15 | 19.19 | -29.3% |
| TAS1 | 14.70 | 11.99 | -18.4% |
| VIC1 | 16.99 | 13.30 | -21.7% |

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
