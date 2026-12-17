# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T20:25:00+11:00`
- **Published (Sydney):** `2026-12-17T20:17:45.126176+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `fc19a9a2bdf5ac3952a4e589e71bc3d444af6b75d95f66e3a098e1d8866bf672`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2025.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 170.31 | **160.25** | 141.2 / 159.9 / 180.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 159.40 | **165.71** | 147.3 / 164.4 / 187.8 | +0.0 MW | +0.0 MW |
| **SA1** | 108.92 | **110.10** | 92.8 / 110.4 / 126.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 75.02 | **78.80** | 70.4 / 78.2 / 89.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.88 | **32.19** | 17.9 / 30.1 / 51.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2316` (`v3`: 825 · `v4`: 1491)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,140,293.79` vs AEMO Baseline `A$907,987.25` (**+232,306.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,123,090.41` vs AEMO Baseline `A$890,392.01` (**+232,698.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,896.33` vs AEMO Baseline `A$33,678.51` (**-4,782.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,144,211.48` (`557.5 MWh`) vs AEMO Baseline `A$948,174.12` (`711.1 MWh`) (**+196,037.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.72 | 11.48 | -31.4% |
| QLD1 | 14.78 | 10.76 | -27.2% |
| SA1 | 45.11 | 37.99 | -15.8% |
| TAS1 | 15.90 | 12.25 | -22.9% |
| VIC1 | 16.02 | 12.85 | -19.7% |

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
