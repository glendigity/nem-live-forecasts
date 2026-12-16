# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T07:00:00+11:00`
- **Published (Sydney):** `2026-12-17T06:52:11.596656+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `572d4d4cdd81959b57c389bc295e9f12d3feb7058152aefb1b5b04ee8345ca95`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0700.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 122.02 | **108.58** | 92.1 / 109.4 / 122.4 | +0.0 MW | +100.0 MW |
| **QLD1** | 110.25 | **101.82** | 86.5 / 102.5 / 114.6 | +100.0 MW | +100.0 MW |
| **SA1** | 73.20 | **73.04** | 57.4 / 73.0 / 88.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 39.10 | **38.97** | 33.7 / 39.0 / 44.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **1.25** | -2.5 / 1.0 / 5.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2157` (`v3`: 825 · `v4`: 1332)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,112,587.71` vs AEMO Baseline `A$911,381.80` (**+201,205.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,096,517.18` vs AEMO Baseline `A$894,910.20` (**+201,606.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,350.94` vs AEMO Baseline `A$30,932.04` (**-4,581.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,117,678.14` (`483.4 MWh`) vs AEMO Baseline `A$922,805.03` (`579.8 MWh`) (**+194,873.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.13 | 11.17 | -30.7% |
| QLD1 | 13.63 | 10.04 | -26.3% |
| SA1 | 47.71 | 40.17 | -15.8% |
| TAS1 | 14.66 | 12.20 | -16.8% |
| VIC1 | 16.78 | 13.46 | -19.8% |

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
