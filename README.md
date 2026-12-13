# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T06:15:00+11:00`
- **Published (Sydney):** `2026-12-14T06:07:09.306018+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `6291f748054ed24f91e0e9541e940689ddd0284c64803285d2d4dafc739b89c5`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0615.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.68 | **169.67** | 155.2 / 169.4 / 184.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 136.52 | **146.95** | 135.6 / 146.6 / 159.2 | +0.0 MW | +0.0 MW |
| **SA1** | 140.00 | **148.42** | 135.1 / 147.2 / 165.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 117.28 | **117.67** | 107.1 / 117.7 / 128.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 131.60 | **134.25** | 121.1 / 134.4 / 146.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1634` (`v3`: 825 · `v4`: 809)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$634,078.27` vs AEMO Baseline `A$498,611.34` (**+135,466.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$621,407.53` vs AEMO Baseline `A$486,349.84` (**+135,057.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$18,064.71` vs AEMO Baseline `A$19,914.66` (**-1,849.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$577,533.41` (`72.6 MWh`) vs AEMO Baseline `A$450,105.17` (`109.6 MWh`) (**+127,428.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.98 | 11.15 | -20.3% |
| QLD1 | 14.36 | 10.72 | -25.4% |
| SA1 | 27.63 | 19.27 | -30.3% |
| TAS1 | 13.98 | 12.04 | -13.9% |
| VIC1 | 17.43 | 13.67 | -21.6% |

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
