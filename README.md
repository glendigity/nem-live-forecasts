# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T06:05:00+11:00`
- **Published (Sydney):** `2026-12-11T05:57:14.758078+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `89d8fee2f3fc58e4bd775a5043f6858e83905e04c149d09dc02450f23100ee62`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 215.14 | **196.99** | 161.1 / 198.5 / 229.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 198.81 | **199.62** | 166.5 / 199.7 / 231.4 | -100.0 MW | +0.0 MW |
| **SA1** | 121.26 | **130.77** | 108.3 / 129.4 / 156.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 74.20 | **76.24** | 70.3 / 76.0 / 83.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 69.90 | **88.38** | 65.8 / 85.8 / 116.6 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `786`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$266,006.85` vs AEMO Baseline `A$209,105.45` (**+56,901.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$260,025.17` vs AEMO Baseline `A$204,006.22` (**+56,018.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,430.13` vs AEMO Baseline `A$7,109.15` (**-679.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$223,539.01` (`241.6 MWh`) vs AEMO Baseline `A$203,089.83` (`455.9 MWh`) (**+20,449.17**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.73 | 11.28 | -3.8% |
| QLD1 | 12.22 | 10.22 | -16.4% |
| SA1 | 25.61 | 16.51 | -35.5% |
| TAS1 | 11.78 | 9.50 | -19.4% |
| VIC1 | 13.21 | 10.54 | -20.2% |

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
