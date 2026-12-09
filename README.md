# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T22:20:00+11:00`
- **Published (Sydney):** `2026-12-09T22:12:07.992951+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `0f751f246ebb847ed400dd4d38ebbd3cfe5982704d497a1eeb0a0859a1a3a618`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **117.64** | 109.2 / 117.4 / 127.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 106.63 | **115.45** | 108.1 / 114.8 / 124.7 | +0.0 MW | +0.0 MW |
| **SA1** | 112.11 | **76.04** | 34.0 / 70.7 / 133.7 | +0.0 MW | +100.0 MW |
| **TAS1** | 6.67 | **9.58** | 6.4 / 8.9 / 15.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 7.06 | **12.18** | 7.8 / 11.4 / 19.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `408`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,518.11` vs AEMO Baseline `A$102,411.06` (**+19,107.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,111.66` vs AEMO Baseline `A$99,456.40` (**+18,655.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,444.69` vs AEMO Baseline `A$3,989.76` (**-545.07**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$150,666.63` (`998.2 MWh`) vs AEMO Baseline `A$123,917.33` (`905.3 MWh`) (**+26,749.30**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.60 | 10.09 | -4.8% |
| QLD1 | 10.37 | 8.44 | -18.7% |
| SA1 | 18.40 | 12.84 | -30.2% |
| TAS1 | 13.67 | 10.89 | -20.3% |
| VIC1 | 14.21 | 11.35 | -20.1% |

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
