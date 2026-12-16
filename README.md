# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T08:40:00+11:00`
- **Published (Sydney):** `2026-12-17T08:32:12.065221+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `c55725c54318e9ff21277cac8364469e5a9a95e1adeed2a0b6c5365aa2132a03`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0840.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **79.48** | 67.3 / 79.6 / 91.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 75.95 | **77.11** | 66.4 / 76.9 / 88.6 | +0.0 MW | +100.0 MW |
| **SA1** | 113.44 | **92.27** | 54.4 / 95.2 / 121.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -0.60 | **0.42** | -5.7 / -0.6 / 10.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-0.28** | -6.0 / -0.1 / 4.9 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2181` (`v3`: 825 · `v4`: 1356)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,117,703.85` vs AEMO Baseline `A$921,857.41` (**+195,846.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,101,492.06` vs AEMO Baseline `A$905,177.48` (**+196,314.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,962.99` vs AEMO Baseline `A$31,537.40` (**-4,574.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,118,680.65` (`363.6 MWh`) vs AEMO Baseline `A$923,184.27` (`370.6 MWh`) (**+195,496.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.09 | 11.13 | -30.8% |
| QLD1 | 13.57 | 9.99 | -26.4% |
| SA1 | 47.29 | 39.85 | -15.7% |
| TAS1 | 14.71 | 12.29 | -16.5% |
| VIC1 | 16.60 | 13.33 | -19.7% |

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
