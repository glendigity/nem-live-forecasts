# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T13:00:00+11:00`
- **Published (Sydney):** `2026-12-12T12:53:46.737690+11:00` (**`+74s`** before interval start)
- **SHA-256 Digest:** `7920e494921e733ec6948f46e008198328b459a5bf0453e2eff80b72daaebd83`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 69.52 | **66.81** | 52.2 / 67.3 / 80.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.11 | **80.21** | 66.0 / 80.9 / 92.5 | +0.0 MW | +0.0 MW |
| **SA1** | 10.01 | **-4.23** | -26.2 / -1.8 / 10.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -46.52 | **-10.12** | -37.5 / -10.0 / 16.8 | -100.0 MW | -100.0 MW |
| **VIC1** | -44.35 | **-5.22** | -34.6 / -2.9 / 16.4 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1147` (`v3`: 825 · `v4`: 322)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$416,265.96` vs AEMO Baseline `A$343,112.36` (**+73,153.60**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$407,104.87` vs AEMO Baseline `A$334,493.87` (**+72,610.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,120.75` vs AEMO Baseline `A$11,201.98` (**-1,081.23**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$419,072.04` (`315.0 MWh`) vs AEMO Baseline `A$340,679.59` (`242.0 MWh`) (**+78,392.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.27 | 11.48 | -13.5% |
| QLD1 | 14.19 | 10.98 | -22.6% |
| SA1 | 24.24 | 16.68 | -31.2% |
| TAS1 | 13.14 | 10.37 | -21.0% |
| VIC1 | 16.89 | 12.70 | -24.8% |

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
