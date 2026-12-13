# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T06:00:00+11:00`
- **Published (Sydney):** `2026-12-14T05:52:11.819122+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `ff3b1f7d6ef84fc1bb9889badd6dd727c544bc7f3beef038b37bff54cbfc2559`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0600.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.68 | **166.77** | 153.0 / 166.6 / 181.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 136.52 | **143.62** | 132.9 / 143.3 / 155.0 | +0.0 MW | +0.0 MW |
| **SA1** | 138.04 | **145.70** | 133.0 / 144.6 / 161.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 112.85 | **113.05** | 100.2 / 112.9 / 126.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 127.08 | **130.12** | 116.9 / 130.2 / 142.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1628` (`v3`: 825 · `v4`: 803)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$634,078.27` vs AEMO Baseline `A$498,611.34` (**+135,466.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$621,407.53` vs AEMO Baseline `A$486,349.84` (**+135,057.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,905.37` vs AEMO Baseline `A$19,755.38` (**-1,850.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$581,585.99` (`72.6 MWh`) vs AEMO Baseline `A$453,759.28` (`109.6 MWh`) (**+127,826.71**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.02 | 11.17 | -20.3% |
| QLD1 | 14.39 | 10.74 | -25.3% |
| SA1 | 27.68 | 19.31 | -30.2% |
| TAS1 | 13.99 | 12.05 | -13.8% |
| VIC1 | 17.46 | 13.70 | -21.5% |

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
