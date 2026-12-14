# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T00:25:00+11:00`
- **Published (Sydney):** `2026-12-15T00:17:11.173244+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `3ff8c215b99a4b6248f753b6f27301e537812c0024cd0fcfe8d23991f88568ac`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0025.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 135.93 | **133.10** | 124.2 / 133.0 / 142.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 109.24 | **113.40** | 106.4 / 113.1 / 121.4 | +0.0 MW | +0.0 MW |
| **SA1** | 114.74 | **119.20** | 110.2 / 118.4 / 130.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 107.74 | **106.44** | 99.8 / 106.5 / 112.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 116.98 | **117.06** | 109.3 / 116.9 / 125.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1840` (`v3`: 825 · `v4`: 1015)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$623,895.31` vs AEMO Baseline `A$447,427.36` (**+176,467.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$609,880.84` vs AEMO Baseline `A$433,338.07` (**+176,542.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,552.33` vs AEMO Baseline `A$23,385.67` (**-1,833.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$644,620.06` (`623.7 MWh`) vs AEMO Baseline `A$481,311.21` (`739.2 MWh`) (**+163,308.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.49 | 11.94 | -31.7% |
| QLD1 | 14.63 | 10.76 | -26.5% |
| SA1 | 26.68 | 18.84 | -29.4% |
| TAS1 | 14.60 | 11.85 | -18.8% |
| VIC1 | 16.74 | 13.14 | -21.5% |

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
