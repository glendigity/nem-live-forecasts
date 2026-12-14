# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T17:20:00+11:00`
- **Published (Sydney):** `2026-12-14T17:13:17.585167+11:00` (**`+103s`** before interval start)
- **SHA-256 Digest:** `e900ffe74ff2178c745eddf470769133665954d8ad0ba2af0de878fe9d8d7c79`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1720.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 92.28 | **110.17** | 90.2 / 108.9 / 133.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.51 | **100.77** | 80.7 / 99.0 / 126.2 | -100.0 MW | -100.0 MW |
| **SA1** | 112.44 | **114.65** | 93.4 / 115.1 / 134.1 | +0.0 MW | -100.0 MW |
| **TAS1** | 250.02 | **85.17** | 39.2 / 86.4 / 133.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 259.41 | **97.01** | 54.0 / 96.0 / 147.9 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1757` (`v3`: 825 · `v4`: 932)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$621,939.02` vs AEMO Baseline `A$461,922.77` (**+160,016.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$608,257.87` vs AEMO Baseline `A$448,391.81` (**+159,866.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,624.62` vs AEMO Baseline `A$22,464.63` (**-1,840.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$639,707.17` (`634.1 MWh`) vs AEMO Baseline `A$486,294.50` (`609.0 MWh`) (**+153,412.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.42 | 12.03 | -31.0% |
| QLD1 | 14.76 | 10.94 | -25.9% |
| SA1 | 27.05 | 19.16 | -29.2% |
| TAS1 | 14.82 | 12.00 | -19.0% |
| VIC1 | 16.94 | 13.28 | -21.6% |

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
