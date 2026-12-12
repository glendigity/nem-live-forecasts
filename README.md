# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T17:00:00+11:00`
- **Published (Sydney):** `2026-12-12T16:52:09.746534+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `bcff6cefb7574a2886cd11dfaac134430a38f8faaedaf1ba4b1b069f70e7555d`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1700.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.01 | **155.40** | 133.1 / 155.9 / 176.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 128.44 | **139.18** | 121.0 / 138.1 / 161.4 | +0.0 MW | +0.0 MW |
| **SA1** | 381.00 | **371.14** | 238.0 / 370.2 / 510.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 76.02 | **76.33** | 57.6 / 77.8 / 90.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 77.91 | **98.23** | 62.8 / 97.6 / 134.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1192` (`v3`: 825 · `v4`: 367)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$409,688.56` vs AEMO Baseline `A$331,558.10` (**+78,130.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$399,919.42` vs AEMO Baseline `A$322,287.53` (**+77,631.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,602.07` vs AEMO Baseline `A$11,697.46` (**-1,095.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$415,799.95` (`732.6 MWh`) vs AEMO Baseline `A$328,281.96` (`621.7 MWh`) (**+87,517.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.14 | 11.28 | -14.1% |
| QLD1 | 14.00 | 10.86 | -22.5% |
| SA1 | 25.77 | 18.24 | -29.2% |
| TAS1 | 13.09 | 10.36 | -20.9% |
| VIC1 | 16.68 | 12.55 | -24.8% |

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
