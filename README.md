# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T07:10:00+11:00`
- **Published (Sydney):** `2026-12-14T07:02:07.951095+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `12c725974d52c359ff8219a59632e6939f7abab2c57bdad5f8c8ec99acbb9422`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.72 | **131.99** | 115.6 / 132.2 / 147.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **100.06** | 87.2 / 100.8 / 110.6 | +0.0 MW | +100.0 MW |
| **SA1** | 127.37 | **124.48** | 107.7 / 124.2 / 141.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 106.18 | **100.80** | 90.2 / 101.1 / 110.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 119.14 | **112.64** | 97.5 / 113.4 / 124.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1644` (`v3`: 825 · `v4`: 819)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$634,074.45` vs AEMO Baseline `A$492,448.47` (**+141,625.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$621,388.29` vs AEMO Baseline `A$480,121.55` (**+141,266.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$18,463.05` vs AEMO Baseline `A$20,315.91` (**-1,852.86**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$593,169.45` (`72.6 MWh`) vs AEMO Baseline `A$463,437.82` (`155.7 MWh`) (**+129,731.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.98 | 11.16 | -20.2% |
| QLD1 | 14.34 | 10.71 | -25.3% |
| SA1 | 27.52 | 19.20 | -30.2% |
| TAS1 | 13.96 | 12.03 | -13.8% |
| VIC1 | 17.39 | 13.64 | -21.6% |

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
