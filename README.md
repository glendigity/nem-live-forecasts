# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T16:45:00+11:00`
- **Published (Sydney):** `2026-12-09T16:38:11.072221+11:00` (**`+109s`** before interval start)
- **SHA-256 Digest:** `b6c9985c85851da959b7325b4f429285b395e9baba063990f6112aec0fd95c0f`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.51 | **63.26** | 49.7 / 62.3 / 80.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 72.50 | **90.65** | 72.4 / 87.6 / 119.0 | +0.0 MW | -100.0 MW |
| **SA1** | -62.98 | **-59.42** | -70.5 / -58.8 / -50.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.04 | **1.08** | -3.2 / 1.3 / 4.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -68.41 | **-65.50** | -77.3 / -64.7 / -56.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `342`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$118,210.45` vs AEMO Baseline `A$98,102.64` (**+20,107.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$115,211.62` vs AEMO Baseline `A$95,447.99` (**+19,763.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,765.83` vs AEMO Baseline `A$3,143.06` (**-377.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$117,973.70` (`806.3 MWh`) vs AEMO Baseline `A$98,592.10` (`879.5 MWh`) (**+19,381.60**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.94 | 9.38 | -5.6% |
| QLD1 | 9.93 | 7.97 | -19.8% |
| SA1 | 17.68 | 12.65 | -28.4% |
| TAS1 | 14.97 | 11.59 | -22.6% |
| VIC1 | 13.61 | 9.69 | -28.8% |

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
