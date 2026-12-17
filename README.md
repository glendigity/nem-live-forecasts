# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T18:10:00+11:00`
- **Published (Sydney):** `2026-12-17T18:03:13.990676+11:00` (**`+107s`** before interval start)
- **SHA-256 Digest:** `e081df276d0ab4df684dd194f82d4770a24b56ff37ffacc76403c95f5e668956`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 115.47 | **142.38** | 117.4 / 139.3 / 176.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 173.97 | **175.56** | 146.2 / 173.5 / 212.0 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-17.99** | -26.3 / -17.9 / -9.9 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **-6.45** | -9.7 / -6.8 / -1.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.51 | **-7.16** | -12.6 / -7.0 / -2.4 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2288` (`v3`: 825 · `v4`: 1463)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,132,081.40` vs AEMO Baseline `A$918,090.81` (**+213,990.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,115,169.69` vs AEMO Baseline `A$900,853.90` (**+214,315.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,753.70` vs AEMO Baseline `A$33,526.36` (**-4,772.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,128,729.25` (`439.1 MWh`) vs AEMO Baseline `A$929,947.55` (`497.8 MWh`) (**+198,781.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.78 | 11.52 | -31.4% |
| QLD1 | 14.82 | 10.78 | -27.3% |
| SA1 | 45.46 | 38.34 | -15.7% |
| TAS1 | 15.89 | 12.33 | -22.4% |
| VIC1 | 16.03 | 12.90 | -19.6% |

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
