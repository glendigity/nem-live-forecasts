# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T00:15:00+11:00`
- **Published (Sydney):** `2026-12-11T00:07:09.233743+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `bb2df60ae42061d723d88f0ec839a206daf1a400448b0b2f4b17db95097c6b0d`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 157.07 | **158.92** | 142.9 / 158.5 / 176.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 145.15 | **158.05** | 143.0 / 156.7 / 176.8 | +0.0 MW | +0.0 MW |
| **SA1** | 114.25 | **115.00** | 104.8 / 115.0 / 125.1 | +100.0 MW | +0.0 MW |
| **TAS1** | 90.84 | **87.92** | 76.8 / 88.5 / 97.1 | +100.0 MW | +0.0 MW |
| **VIC1** | 103.13 | **101.30** | 86.9 / 101.6 / 114.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `720`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$219,695.30` vs AEMO Baseline `A$178,421.20` (**+41,274.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$214,106.34` vs AEMO Baseline `A$173,688.64` (**+40,417.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,119.43` vs AEMO Baseline `A$6,788.81` (**-669.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$234,439.19` (`634.1 MWh`) vs AEMO Baseline `A$203,613.51` (`703.1 MWh`) (**+30,825.68**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.74 | 11.22 | -4.4% |
| QLD1 | 12.03 | 10.03 | -16.6% |
| SA1 | 26.84 | 17.20 | -35.9% |
| TAS1 | 12.08 | 9.61 | -20.5% |
| VIC1 | 13.55 | 10.72 | -20.9% |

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
