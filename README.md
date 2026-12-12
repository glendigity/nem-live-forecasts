# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T19:55:00+11:00`
- **Published (Sydney):** `2026-12-12T19:47:08.450590+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `bd0455570af899776eeb66887495d970e142b9007d6fae974be3a4848e980e8b`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1955.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.99 | **282.18** | 245.7 / 282.2 / 318.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 265.00 | **280.19** | 251.4 / 278.6 / 312.5 | +0.0 MW | +0.0 MW |
| **SA1** | 780.00 | **519.26** | 371.4 / 506.8 / 709.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 555.21 | **329.70** | 201.9 / 319.8 / 493.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 633.07 | **431.76** | 322.2 / 424.0 / 565.7 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1227` (`v3`: 825 · `v4`: 402)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$445,331.40` vs AEMO Baseline `A$363,724.41` (**+81,607.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$435,320.59` vs AEMO Baseline `A$354,203.84` (**+81,116.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$11,366.85` vs AEMO Baseline `A$12,486.19` (**-1,119.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$471,433.59` (`604.3 MWh`) vs AEMO Baseline `A$357,380.08` (`467.5 MWh`) (**+114,053.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.34 | 11.36 | -14.9% |
| QLD1 | 14.57 | 10.93 | -25.0% |
| SA1 | 27.94 | 20.22 | -27.6% |
| TAS1 | 13.90 | 11.54 | -17.0% |
| VIC1 | 17.95 | 14.11 | -21.4% |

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
