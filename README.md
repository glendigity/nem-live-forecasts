# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T18:45:00+11:00`
- **Published (Sydney):** `2026-12-09T18:37:13.521198+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `a001a6e91986a869c8889c504ad652e138cb7b1a9b568ffc9fef7c4f33a06364`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1845.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **115.06** | 101.1 / 113.9 / 133.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 107.13 | **125.71** | 111.2 / 122.9 / 149.6 | +0.0 MW | +0.0 MW |
| **SA1** | -9.11 | **-7.33** | -11.9 / -7.6 / -1.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -1.09 | **-1.63** | -10.5 / -0.7 / 3.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -19.99 | **-19.33** | -24.8 / -19.0 / -15.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `366`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,957.63` vs AEMO Baseline `A$102,302.94` (**+19,654.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,697.52` vs AEMO Baseline `A$99,448.28` (**+19,249.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,287.07` vs AEMO Baseline `A$3,820.13` (**-533.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$142,228.30` (`896.7 MWh`) vs AEMO Baseline `A$115,825.21` (`880.0 MWh`) (**+26,403.08**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.90 | 10.19 | -6.5% |
| QLD1 | 10.69 | 8.49 | -20.6% |
| SA1 | 17.68 | 12.89 | -27.1% |
| TAS1 | 14.60 | 11.44 | -21.6% |
| VIC1 | 15.37 | 11.99 | -22.0% |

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
