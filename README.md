# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T20:50:00+11:00`
- **Published (Sydney):** `2026-12-12T20:42:07.919558+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `5a38a594e7e1d423faa12b727e32e4a0c25969428f074cea890e17629faef336`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-2050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 299.99 | **296.14** | 269.4 / 295.7 / 324.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 266.83 | **286.27** | 263.8 / 284.4 / 314.0 | +0.0 MW | +0.0 MW |
| **SA1** | 301.34 | **330.19** | 297.5 / 325.3 / 378.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 256.69 | **256.71** | 221.9 / 258.6 / 285.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 298.12 | **305.78** | 280.3 / 304.2 / 336.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1239` (`v3`: 825 · `v4`: 414)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$488,348.50` vs AEMO Baseline `A$403,867.74` (**+84,480.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$478,236.64` vs AEMO Baseline `A$394,249.67` (**+83,986.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,366.37` vs AEMO Baseline `A$13,786.10` (**-1,419.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$484,001.12` (`494.7 MWh`) vs AEMO Baseline `A$369,613.35` (`378.5 MWh`) (**+114,387.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.44 | 11.44 | -14.9% |
| QLD1 | 14.62 | 11.00 | -24.8% |
| SA1 | 28.98 | 20.83 | -28.1% |
| TAS1 | 14.35 | 12.05 | -16.0% |
| VIC1 | 18.45 | 14.50 | -21.4% |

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
