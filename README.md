# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T02:10:00+11:00`
- **Published (Sydney):** `2026-12-12T02:02:07.536737+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `eedbe73fe4c0c2bd7526036d80889f8528d2ec9f95cbbf2680200d17d9174d57`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **164.88** | 152.4 / 164.8 / 177.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 149.93 | **160.97** | 149.5 / 160.4 / 174.0 | +0.0 MW | +0.0 MW |
| **SA1** | 164.40 | **164.31** | 134.6 / 165.4 / 190.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.65 | **91.33** | 75.0 / 88.0 / 118.1 | +0.0 MW | -100.0 MW |
| **VIC1** | 79.72 | **102.56** | 82.4 / 100.7 / 127.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1024` (`v3`: 825 · `v4`: 199)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$405,373.65` vs AEMO Baseline `A$302,730.14` (**+102,643.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$396,965.21` vs AEMO Baseline `A$294,676.15` (**+102,289.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,212.20` vs AEMO Baseline `A$10,077.28` (**-865.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$368,191.68` (`228.4 MWh`) vs AEMO Baseline `A$290,724.65` (`402.8 MWh`) (**+77,467.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.52 | 11.89 | -12.1% |
| QLD1 | 14.15 | 11.17 | -21.0% |
| SA1 | 25.00 | 16.89 | -32.4% |
| TAS1 | 13.44 | 10.52 | -21.7% |
| VIC1 | 17.46 | 13.08 | -25.1% |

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
