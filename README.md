# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T21:35:00+11:00`
- **Published (Sydney):** `2026-12-16T21:28:17.203671+11:00` (**`+103s`** before interval start)
- **SHA-256 Digest:** `14aab3b676c77e4a648fc36b34893e426ab59858d9ee3435a097d4009d1a2755`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.88 | **122.20** | 113.3 / 122.2 / 131.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 120.68 | **128.16** | 119.9 / 127.6 / 138.2 | +0.0 MW | +0.0 MW |
| **SA1** | 229.44 | **240.17** | 217.0 / 237.4 / 272.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 159.54 | **156.99** | 141.0 / 157.5 / 171.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 180.33 | **180.91** | 167.1 / 180.2 / 197.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2047` (`v3`: 825 · `v4`: 1222)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,083,553.01` vs AEMO Baseline `A$902,576.30` (**+180,976.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,067,998.95` vs AEMO Baseline `A$886,906.59` (**+181,092.36**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,897.08` vs AEMO Baseline `A$29,444.49` (**-4,547.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,079,474.41` (`491.7 MWh`) vs AEMO Baseline `A$891,176.35` (`429.6 MWh`) (**+188,298.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.51 | 11.44 | -30.7% |
| QLD1 | 14.05 | 10.30 | -26.6% |
| SA1 | 49.48 | 41.74 | -15.6% |
| TAS1 | 14.76 | 12.09 | -18.0% |
| VIC1 | 16.71 | 13.15 | -21.3% |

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
