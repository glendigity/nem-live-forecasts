# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T23:20:00+11:00`
- **Published (Sydney):** `2026-12-09T23:12:13.098627+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `9935bbf84781d1903b562e8a3c10f0b450d6a08b421e427ce3c68db4b1d55452`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **112.90** | 104.5 / 112.9 / 121.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **108.31** | 101.4 / 108.0 / 116.1 | +0.0 MW | +0.0 MW |
| **SA1** | 87.03 | **84.54** | 63.9 / 84.6 / 104.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 31.52 | **31.13** | 23.3 / 30.9 / 39.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 34.33 | **36.56** | 25.3 / 35.8 / 49.7 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `420`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,518.11` vs AEMO Baseline `A$102,411.06` (**+19,107.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,111.66` vs AEMO Baseline `A$99,456.40` (**+18,655.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,473.77` vs AEMO Baseline `A$4,020.16` (**-546.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$148,162.10` (`998.2 MWh`) vs AEMO Baseline `A$122,125.09` (`905.3 MWh`) (**+26,037.01**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.35 | 9.92 | -4.1% |
| QLD1 | 10.28 | 8.28 | -19.5% |
| SA1 | 18.36 | 12.80 | -30.3% |
| TAS1 | 13.48 | 10.76 | -20.2% |
| VIC1 | 14.04 | 11.24 | -20.0% |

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
