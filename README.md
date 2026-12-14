# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T13:05:00+11:00`
- **Published (Sydney):** `2026-12-14T12:57:37.600548+11:00` (**`+143s`** before interval start)
- **SHA-256 Digest:** `c63e958981e3b940ebcddf3a0abea61dbd8d10436555a18bbc3b92b8f5a53716`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 86.14 | **95.61** | 71.1 / 95.6 / 119.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 71.00 | **72.62** | 55.0 / 73.4 / 87.8 | +0.0 MW | +0.0 MW |
| **SA1** | 190.00 | **190.19** | 114.8 / 189.4 / 270.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 14.98 | **9.14** | -7.8 / 10.9 / 20.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.00 | **-3.20** | -10.8 / -3.8 / 6.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1707` (`v3`: 825 · `v4`: 882)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$627,815.32` vs AEMO Baseline `A$496,769.87` (**+131,045.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$614,657.69` vs AEMO Baseline `A$483,893.98` (**+130,763.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,161.79` vs AEMO Baseline `A$21,897.56` (**-1,735.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$611,494.13` (`330.4 MWh`) vs AEMO Baseline `A$479,129.86` (`229.1 MWh`) (**+132,364.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.78 | 10.98 | -20.3% |
| QLD1 | 14.15 | 10.68 | -24.6% |
| SA1 | 27.02 | 18.83 | -30.3% |
| TAS1 | 14.32 | 12.09 | -15.6% |
| VIC1 | 17.23 | 13.49 | -21.7% |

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
