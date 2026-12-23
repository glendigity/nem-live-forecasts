# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T17:30:00+11:00`
- **Published (Sydney):** `2026-12-23T17:22:14.413386+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `bba398df1b4bdb391bc6326dc347d38f84091fe2e389db5aa3e7fb590b0d492e`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.06 | **97.25** | 81.1 / 96.9 / 114.5 | +100.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **95.71** | 80.0 / 93.9 / 116.9 | +0.0 MW | +0.0 MW |
| **SA1** | -15.45 | **-16.99** | -25.6 / -16.4 / -10.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 25.14 | **4.21** | -19.1 / 3.0 / 31.6 | +0.0 MW | +100.0 MW |
| **VIC1** | -5.09 | **-7.06** | -14.0 / -6.6 / -1.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3946` (`v3`: 825 · `v4`: 1516 · `v5`: 1605)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,825,637.57` vs AEMO Baseline `A$1,534,636.18` (**+291,001.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,795,664.51` vs AEMO Baseline `A$1,504,905.71` (**+290,758.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,694.70` vs AEMO Baseline `A$50,779.35` (**-6,084.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,854,834.84` (`647.7 MWh`) vs AEMO Baseline `A$1,562,319.28` (`566.8 MWh`) (**+292,515.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.75 | 10.07 | -26.7% |
| QLD1 | 11.80 | 8.78 | -25.6% |
| SA1 | 33.97 | 28.01 | -17.5% |
| TAS1 | 17.93 | 13.86 | -22.7% |
| VIC1 | 26.52 | 18.96 | -28.5% |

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
