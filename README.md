# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T05:30:00+11:00`
- **Published (Sydney):** `2026-12-15T05:23:33.960094+11:00` (**`+87s`** before interval start)
- **SHA-256 Digest:** `91650f5e708f606ac6c2a052fb72fc60bc88d2e6bd43ff91e2a9f131b0fb3c45`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0530.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.01 | **145.62** | 135.4 / 145.9 / 155.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 113.87 | **116.70** | 109.4 / 116.6 / 124.3 | +0.0 MW | +0.0 MW |
| **SA1** | 127.53 | **129.83** | 119.5 / 129.4 / 141.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 117.59 | **117.76** | 111.2 / 117.7 / 124.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 128.48 | **126.94** | 117.9 / 127.0 / 135.6 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1896` (`v3`: 825 · `v4`: 1071)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$629,345.18` vs AEMO Baseline `A$469,635.26` (**+159,709.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$615,280.70` vs AEMO Baseline `A$455,362.64` (**+159,918.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$22,562.56` vs AEMO Baseline `A$24,384.64` (**-1,822.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$646,408.66` (`569.5 MWh`) vs AEMO Baseline `A$483,382.48` (`540.3 MWh`) (**+163,026.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.24 | 11.76 | -31.8% |
| QLD1 | 14.30 | 10.57 | -26.1% |
| SA1 | 26.04 | 18.38 | -29.4% |
| TAS1 | 14.34 | 11.67 | -18.6% |
| VIC1 | 16.38 | 12.88 | -21.4% |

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
