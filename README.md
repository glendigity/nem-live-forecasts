# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T19:30:00+11:00`
- **Published (Sydney):** `2026-12-12T19:22:39.420864+11:00` (**`+141s`** before interval start)
- **SHA-256 Digest:** `f3ea9d5e436819a0e97f939c4460607434e6943a3f8e5d8c82236334bd21b555`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 246.60 | **267.85** | 234.4 / 265.8 / 307.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 230.81 | **276.29** | 240.4 / 272.2 / 323.3 | +0.0 MW | +0.0 MW |
| **SA1** | 238.27 | **319.93** | 260.8 / 308.7 / 411.0 | +0.0 MW | -100.0 MW |
| **TAS1** | 205.31 | **203.84** | 149.6 / 205.6 / 253.9 | +100.0 MW | +0.0 MW |
| **VIC1** | 232.90 | **267.80** | 233.8 / 263.9 / 313.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1222` (`v3`: 825 · `v4`: 397)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$439,695.90` vs AEMO Baseline `A$362,455.32` (**+77,240.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$429,710.09` vs AEMO Baseline `A$352,943.08` (**+76,767.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$11,338.79` vs AEMO Baseline `A$12,384.38` (**-1,045.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$465,388.05` (`631.4 MWh`) vs AEMO Baseline `A$352,590.33` (`476.6 MWh`) (**+112,797.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.34 | 11.36 | -14.9% |
| QLD1 | 14.49 | 10.92 | -24.6% |
| SA1 | 27.85 | 20.06 | -28.0% |
| TAS1 | 13.93 | 11.35 | -18.5% |
| VIC1 | 17.97 | 13.73 | -23.6% |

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
