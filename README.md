# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T10:50:00+11:00`
- **Published (Sydney):** `2026-12-12T10:42:28.938893+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `815a72c91745ccf3ac2c1a6e616655c7b5c186d365bff486fc909c32426ce230`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.53 | **83.09** | 72.4 / 83.3 / 93.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 82.86 | **84.32** | 75.0 / 84.2 / 94.2 | +0.0 MW | +0.0 MW |
| **SA1** | -5.22 | **-4.76** | -10.3 / -4.5 / -0.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 1.29 | **1.13** | -3.1 / 1.0 / 5.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 1.21 | **2.02** | -4.1 / 2.3 / 7.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1128` (`v3`: 825 · `v4`: 303)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$420,647.15` vs AEMO Baseline `A$346,878.28` (**+73,768.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$411,633.56` vs AEMO Baseline `A$338,368.13` (**+73,265.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,053.77` vs AEMO Baseline `A$11,130.43` (**-1,076.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$419,331.97` (`207.4 MWh`) vs AEMO Baseline `A$339,043.10` (`142.2 MWh`) (**+80,288.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.38 | 11.57 | -13.6% |
| QLD1 | 14.33 | 11.08 | -22.7% |
| SA1 | 24.61 | 16.93 | -31.2% |
| TAS1 | 13.26 | 10.49 | -21.0% |
| VIC1 | 17.08 | 12.84 | -24.8% |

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
