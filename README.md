# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T11:50:00+11:00`
- **Published (Sydney):** `2026-12-12T11:43:28.434041+11:00` (**`+92s`** before interval start)
- **SHA-256 Digest:** `f39d2b2c1bd758b3b5e6253b9aa44530b78892d9baf20e26cbc82e5bda907508`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.81 | **69.44** | 58.0 / 69.5 / 81.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.88 | **78.37** | 67.8 / 78.8 / 87.7 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-5.43** | -10.4 / -5.2 / -1.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -14.33 | **-13.36** | -18.7 / -13.6 / -7.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -13.45 | **-12.87** | -20.5 / -12.5 / -6.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1137` (`v3`: 825 · `v4`: 312)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$420,016.36` vs AEMO Baseline `A$346,878.28` (**+73,138.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$410,955.27` vs AEMO Baseline `A$338,368.13` (**+72,587.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,083.52` vs AEMO Baseline `A$11,161.46` (**-1,077.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$419,211.04` (`222.8 MWh`) vs AEMO Baseline `A$338,031.68` (`142.2 MWh`) (**+81,179.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.31 | 11.51 | -13.5% |
| QLD1 | 14.26 | 11.02 | -22.7% |
| SA1 | 24.44 | 16.82 | -31.2% |
| TAS1 | 13.22 | 10.44 | -21.0% |
| VIC1 | 17.01 | 12.78 | -24.8% |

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
