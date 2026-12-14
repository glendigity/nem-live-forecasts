# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T23:40:00+11:00`
- **Published (Sydney):** `2026-12-14T23:32:10.580831+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `7efe2c827a112aad2ed5123597c826ca7d0125a814dfe2eb2351edf2d08071d8`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-2340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 131.10 | **128.04** | 120.2 / 128.1 / 135.7 | +100.0 MW | +100.0 MW |
| **QLD1** | 110.13 | **114.21** | 107.5 / 114.0 / 121.5 | +0.0 MW | +0.0 MW |
| **SA1** | 114.05 | **115.59** | 107.3 / 115.4 / 124.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 94.04 | **94.48** | 89.4 / 94.4 / 99.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 105.52 | **105.22** | 98.3 / 105.2 / 112.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1835` (`v3`: 825 · `v4`: 1010)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$623,895.31` vs AEMO Baseline `A$447,427.36` (**+176,467.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$609,880.84` vs AEMO Baseline `A$433,338.07` (**+176,542.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,513.30` vs AEMO Baseline `A$23,346.65` (**-1,833.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$644,823.32` (`623.7 MWh`) vs AEMO Baseline `A$481,474.58` (`739.2 MWh`) (**+163,348.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.51 | 11.96 | -31.7% |
| QLD1 | 14.67 | 10.78 | -26.5% |
| SA1 | 26.75 | 18.88 | -29.4% |
| TAS1 | 14.64 | 11.87 | -18.9% |
| VIC1 | 16.78 | 13.18 | -21.5% |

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
