# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T06:45:00+11:00`
- **Published (Sydney):** `2026-12-13T06:37:09.532911+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `db1dc8762d25e51fddfdb7a523626d618bc31ee65d1f36aae5f404d96280f45f`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 123.87 | **116.27** | 103.1 / 116.8 / 127.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 111.59 | **110.25** | 98.4 / 110.5 / 121.4 | +100.0 MW | +0.0 MW |
| **SA1** | 114.90 | **115.73** | 103.0 / 115.9 / 127.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 104.40 | **100.45** | 90.3 / 100.9 / 109.2 | +100.0 MW | +0.0 MW |
| **VIC1** | 114.43 | **112.26** | 99.7 / 112.6 / 123.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1355` (`v3`: 825 · `v4`: 530)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$581,424.92` vs AEMO Baseline `A$467,758.03` (**+113,666.89**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$570,721.58` vs AEMO Baseline `A$457,588.60` (**+113,132.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$14,780.95` vs AEMO Baseline `A$16,250.75` (**-1,469.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$534,921.90` (`53.8 MWh`) vs AEMO Baseline `A$426,413.81` (`81.5 MWh`) (**+108,508.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.11 | 11.62 | -17.7% |
| QLD1 | 14.89 | 11.15 | -25.1% |
| SA1 | 28.00 | 20.16 | -28.0% |
| TAS1 | 14.35 | 12.31 | -14.2% |
| VIC1 | 18.20 | 14.34 | -21.2% |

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
