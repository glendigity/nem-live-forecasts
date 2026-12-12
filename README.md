# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T01:40:00+11:00`
- **Published (Sydney):** `2026-12-13T01:32:08.761696+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `e8d00c8cdb8c5cdeddee0cb31f7424ec1d978b0e193c2e1a857234879e6b98e8`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 271.90 | **208.38** | 169.6 / 207.1 / 252.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 218.50 | **188.66** | 154.4 / 187.7 / 225.9 | +0.0 MW | +0.0 MW |
| **SA1** | 242.17 | **224.11** | 187.5 / 223.2 / 263.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 224.25 | **185.55** | 146.7 / 188.0 / 217.9 | +0.0 MW | +85.0 MW |
| **VIC1** | 256.20 | **213.02** | 181.3 / 213.1 / 245.0 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1296` (`v3`: 825 · `v4`: 471)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$553,646.57` vs AEMO Baseline `A$451,071.90` (**+102,574.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$543,260.95` vs AEMO Baseline `A$441,248.41` (**+102,012.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,963.75` vs AEMO Baseline `A$14,409.92` (**-1,446.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$495,983.19` (`231.2 MWh`) vs AEMO Baseline `A$385,348.91` (`189.2 MWh`) (**+110,634.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.64 | 11.49 | -15.8% |
| QLD1 | 14.70 | 10.99 | -25.2% |
| SA1 | 28.73 | 20.57 | -28.4% |
| TAS1 | 14.40 | 12.47 | -13.4% |
| VIC1 | 18.36 | 14.52 | -20.9% |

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
