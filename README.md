# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T12:25:00+11:00`
- **Published (Sydney):** `2026-12-15T12:17:09.359972+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `d931da20a05dcab22c942fe748a6d5e1f5d38e8167ffaaabf2a92e23cb76e597`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-1225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.24 | **112.37** | 101.5 / 112.3 / 124.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 95.94 | **98.86** | 89.7 / 98.7 / 108.8 | +0.0 MW | +0.0 MW |
| **SA1** | 154.13 | **151.65** | 126.6 / 152.8 / 173.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-2.75** | -10.9 / -4.5 / 11.8 | -100.0 MW | -100.0 MW |
| **VIC1** | -13.45 | **-8.62** | -14.3 / -9.3 / -0.7 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1976` (`v3`: 825 · `v4`: 1151)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,054,972.22` vs AEMO Baseline `A$922,582.08` (**+132,390.14**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,040,089.18` vs AEMO Baseline `A$907,456.12` (**+132,633.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,855.88` vs AEMO Baseline `A$27,914.15` (**-4,058.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,059,313.66` (`417.4 MWh`) vs AEMO Baseline `A$912,398.45` (`200.0 MWh`) (**+146,915.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.75 | 11.50 | -31.3% |
| QLD1 | 13.88 | 10.31 | -25.7% |
| SA1 | 50.55 | 42.62 | -15.7% |
| TAS1 | 14.77 | 12.08 | -18.2% |
| VIC1 | 16.88 | 13.34 | -21.0% |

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
