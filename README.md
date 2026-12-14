# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T12:20:00+11:00`
- **Published (Sydney):** `2026-12-14T12:12:13.086944+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `148c52119024746662e479969693543aeb7499e9793fc990b3dd7344d5d621c6`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -15.48 | **46.11** | 6.3 / 46.9 / 80.7 | -100.0 MW | -100.0 MW |
| **QLD1** | 110.00 | **51.14** | 16.2 / 48.5 / 98.5 | +0.0 MW | +70.0 MW |
| **SA1** | 23.50 | **45.83** | 9.7 / 44.4 / 87.1 | -100.0 MW | -100.0 MW |
| **TAS1** | 40.06 | **1.15** | -30.7 / 2.0 / 33.0 | -100.0 MW | +0.0 MW |
| **VIC1** | -8.95 | **-0.83** | -12.2 / -1.3 / 12.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1702` (`v3`: 825 · `v4`: 877)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$628,590.57` vs AEMO Baseline `A$496,529.98` (**+132,060.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$615,540.86` vs AEMO Baseline `A$483,733.67` (**+131,807.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,138.31` vs AEMO Baseline `A$21,865.90` (**-1,727.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$625,172.55` (`263.5 MWh`) vs AEMO Baseline `A$491,895.75` (`215.1 MWh`) (**+133,276.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.73 | 10.93 | -20.4% |
| QLD1 | 14.08 | 10.54 | -25.2% |
| SA1 | 27.04 | 18.84 | -30.3% |
| TAS1 | 14.25 | 12.11 | -15.0% |
| VIC1 | 17.26 | 13.52 | -21.7% |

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
