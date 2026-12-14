# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T05:40:00+11:00`
- **Published (Sydney):** `2026-12-15T05:32:14.804242+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `8c60788cc97730e19a4760f8215fc6fec6a1ac67ed3ae0c3481ed97a82f95c0b`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.01 | **146.26** | 135.6 / 146.5 / 156.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.73 | **118.76** | 111.4 / 118.6 / 126.7 | +0.0 MW | +100.0 MW |
| **SA1** | 130.69 | **133.40** | 122.4 / 132.9 / 145.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 119.44 | **119.31** | 111.8 / 119.3 / 126.8 | +100.0 MW | +0.0 MW |
| **VIC1** | 130.50 | **129.14** | 119.1 / 129.3 / 138.6 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1901` (`v3`: 825 · `v4`: 1076)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$629,345.18` vs AEMO Baseline `A$472,567.19` (**+156,778.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$615,280.70` vs AEMO Baseline `A$458,269.56` (**+157,011.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$22,765.62` vs AEMO Baseline `A$24,586.66` (**-1,821.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$647,621.48` (`569.5 MWh`) vs AEMO Baseline `A$483,530.92` (`513.2 MWh`) (**+164,090.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.20 | 11.73 | -31.8% |
| QLD1 | 14.27 | 10.55 | -26.1% |
| SA1 | 26.00 | 18.34 | -29.4% |
| TAS1 | 14.30 | 11.64 | -18.6% |
| VIC1 | 16.34 | 12.85 | -21.4% |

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
