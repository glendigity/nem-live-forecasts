# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T06:10:00+11:00`
- **Published (Sydney):** `2026-12-14T06:02:08.896247+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `0bfe20586625232cc57528ebef8bf16405e80f88ac11d7917aa4e570aefc9e35`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.68 | **172.18** | 153.8 / 171.5 / 192.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 135.66 | **149.20** | 134.6 / 148.6 / 165.2 | +0.0 MW | +0.0 MW |
| **SA1** | 138.04 | **151.18** | 135.6 / 149.5 / 171.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.18 | **100.25** | 87.8 / 98.4 / 118.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 127.28 | **134.50** | 120.1 / 134.2 / 149.4 | +0.0 MW | +0.0 MW |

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
