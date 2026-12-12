# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T20:20:00+11:00`
- **Published (Sydney):** `2026-12-12T20:12:12.772677+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `bd64e2fa15fc613813c9c35d7dcf70b9a5476349e397b932133d5e14c950f1b6`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-2020.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.99 | **296.67** | 269.2 / 296.0 / 326.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 268.53 | **289.06** | 265.1 / 286.7 / 320.0 | +0.0 MW | +0.0 MW |
| **SA1** | 390.00 | **435.76** | 358.2 / 424.1 / 546.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 326.68 | **324.28** | 261.6 / 325.9 / 381.7 | +100.0 MW | +0.0 MW |
| **VIC1** | 372.84 | **384.02** | 331.1 / 379.4 / 450.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1233` (`v3`: 825 · `v4`: 408)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$462,397.71` vs AEMO Baseline `A$374,029.66` (**+88,368.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$452,345.23` vs AEMO Baseline `A$364,475.76` (**+87,869.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,337.34` vs AEMO Baseline `A$13,653.32` (**-1,315.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$476,641.65` (`559.1 MWh`) vs AEMO Baseline `A$359,974.28` (`448.1 MWh`) (**+116,667.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.41 | 11.44 | -14.7% |
| QLD1 | 14.63 | 11.00 | -24.8% |
| SA1 | 28.42 | 20.53 | -27.7% |
| TAS1 | 14.06 | 11.81 | -16.0% |
| VIC1 | 18.12 | 14.28 | -21.2% |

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
