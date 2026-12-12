# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T04:40:00+11:00`
- **Published (Sydney):** `2026-12-13T04:32:08.452572+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `a3e987fe9440c30c04da5b9ad64584e1415a35e08b593a498a59b1188020e18c`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0440.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 177.33 | **161.48** | 145.5 / 162.3 / 175.3 | +100.0 MW | +100.0 MW |
| **QLD1** | 155.73 | **156.60** | 144.5 / 156.4 / 168.9 | +100.0 MW | +100.0 MW |
| **SA1** | 153.54 | **152.18** | 138.5 / 152.3 / 165.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 143.87 | **134.99** | 117.4 / 135.8 / 150.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 160.25 | **152.29** | 138.4 / 152.8 / 164.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1332` (`v3`: 825 · `v4`: 507)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$558,768.68` vs AEMO Baseline `A$447,323.02` (**+111,445.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$548,259.32` vs AEMO Baseline `A$437,300.79` (**+110,958.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$13,775.49` vs AEMO Baseline `A$15,221.35` (**-1,445.86**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$516,259.96` (`214.0 MWh`) vs AEMO Baseline `A$408,698.33` (`224.4 MWh`) (**+107,561.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.17 | 11.67 | -17.7% |
| QLD1 | 14.98 | 11.19 | -25.3% |
| SA1 | 28.33 | 20.38 | -28.1% |
| TAS1 | 14.48 | 12.41 | -14.3% |
| VIC1 | 18.38 | 14.46 | -21.4% |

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
