# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T04:05:00+11:00`
- **Published (Sydney):** `2026-12-12T03:57:11.389715+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `e129578a851822f3828e2a5b76258f5198ad72c2848abf2e52cd491b8a849451`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0405.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **163.98** | 153.0 / 164.2 / 174.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 164.19 | **171.92** | 161.1 / 171.4 / 184.2 | +0.0 MW | +0.0 MW |
| **SA1** | 147.42 | **155.15** | 142.8 / 154.6 / 168.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 120.19 | **122.74** | 116.2 / 122.6 / 129.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 130.50 | **133.06** | 123.4 / 133.2 / 141.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1047` (`v3`: 825 · `v4`: 222)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$419,452.36` vs AEMO Baseline `A$315,102.53` (**+104,349.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$410,934.64` vs AEMO Baseline `A$306,940.21` (**+103,994.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,384.19` vs AEMO Baseline `A$10,352.72` (**-968.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$360,026.65` (`109.9 MWh`) vs AEMO Baseline `A$287,651.90` (`302.1 MWh`) (**+72,374.75**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.51 | 11.88 | -12.0% |
| QLD1 | 14.33 | 11.24 | -21.6% |
| SA1 | 24.99 | 16.84 | -32.6% |
| TAS1 | 13.60 | 10.65 | -21.6% |
| VIC1 | 17.58 | 13.19 | -25.0% |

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
