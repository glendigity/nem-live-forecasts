# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T10:15:00+11:00`
- **Published (Sydney):** `2026-12-14T10:07:10.167098+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `f56aa62f14a658c27d014f2800dd50376f41a9af86e41344752c08fdc4c900f6`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.38 | **106.98** | 91.2 / 106.6 / 124.4 | -100.0 MW | +0.0 MW |
| **QLD1** | 82.43 | **88.32** | 76.3 / 88.1 / 101.3 | -100.0 MW | +0.0 MW |
| **SA1** | 42.66 | **52.20** | 24.9 / 50.4 / 85.9 | +0.0 MW | -100.0 MW |
| **TAS1** | 73.04 | **38.26** | -8.7 / 42.4 / 75.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -5.00 | **5.05** | -6.9 / 2.5 / 25.4 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1680` (`v3`: 825 · `v4`: 855)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$634,797.89` vs AEMO Baseline `A$498,848.39` (**+135,949.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$621,977.76` vs AEMO Baseline `A$486,255.41` (**+135,722.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$19,857.56` vs AEMO Baseline `A$21,606.08` (**-1,748.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$617,101.94` (`94.5 MWh`) vs AEMO Baseline `A$481,489.41` (`84.5 MWh`) (**+135,612.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.79 | 11.01 | -20.1% |
| QLD1 | 14.17 | 10.62 | -25.1% |
| SA1 | 27.16 | 18.94 | -30.3% |
| TAS1 | 13.92 | 11.98 | -13.9% |
| VIC1 | 17.36 | 13.58 | -21.8% |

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
