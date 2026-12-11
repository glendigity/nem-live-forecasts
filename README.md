# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T01:35:00+11:00`
- **Published (Sydney):** `2026-12-12T01:27:09.969473+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `07032b7064cd930a8348485a6955547d8884f115ae4a9ba1608a24e1b1c9abb6`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 173.68 | **168.96** | 157.0 / 169.4 / 179.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 160.50 | **166.51** | 155.6 / 166.3 / 178.0 | +0.0 MW | +0.0 MW |
| **SA1** | 134.67 | **148.41** | 129.6 / 147.1 / 170.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 84.03 | **84.62** | 78.5 / 84.6 / 91.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 90.67 | **91.43** | 83.0 / 91.4 / 100.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1018` (`v3`: 825 · `v4`: 193)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$397,688.62` vs AEMO Baseline `A$292,410.88` (**+105,277.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$389,330.17` vs AEMO Baseline `A$284,423.56` (**+104,906.62**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,178.02` vs AEMO Baseline `A$10,020.30` (**-842.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$367,084.91` (`282.6 MWh`) vs AEMO Baseline `A$288,647.55` (`475.1 MWh`) (**+78,437.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.51 | 11.83 | -12.4% |
| QLD1 | 14.13 | 11.12 | -21.3% |
| SA1 | 25.06 | 16.90 | -32.6% |
| TAS1 | 13.31 | 10.44 | -21.5% |
| VIC1 | 17.33 | 13.00 | -25.0% |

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
