# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T16:05:00+11:00`
- **Published (Sydney):** `2026-12-17T15:57:27.643797+11:00` (**`+153s`** before interval start)
- **SHA-256 Digest:** `afa18d3882134367b45b8b84b42ec66f58b1c5a9e86e0fe0b4c856f983b97c4f`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 116.00 | **145.51** | 112.7 / 144.3 / 182.1 | +0.0 MW | -100.0 MW |
| **QLD1** | 103.84 | **137.11** | 101.8 / 135.2 / 178.5 | +0.0 MW | -100.0 MW |
| **SA1** | -7.10 | **-7.71** | -16.6 / -6.7 / -2.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.02 | **11.22** | -17.7 / 11.7 / 42.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -8.01 | **-8.03** | -15.2 / -7.4 / -3.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2264` (`v3`: 825 · `v4`: 1439)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,138,676.44` vs AEMO Baseline `A$933,101.91` (**+205,574.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,121,937.24` vs AEMO Baseline `A$916,058.14` (**+205,879.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,555.71` vs AEMO Baseline `A$33,317.28` (**-4,761.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,126,490.71` (`308.5 MWh`) vs AEMO Baseline `A$926,451.72` (`319.8 MWh`) (**+200,039.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.60 | 11.35 | -31.6% |
| QLD1 | 14.53 | 10.57 | -27.2% |
| SA1 | 45.94 | 38.74 | -15.7% |
| TAS1 | 15.41 | 12.36 | -19.8% |
| VIC1 | 16.17 | 13.01 | -19.6% |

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
