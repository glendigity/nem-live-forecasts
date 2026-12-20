# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T17:05:00+11:00`
- **Published (Sydney):** `2026-12-20T16:57:12.189736+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `0b2c02f7a0bac3433b79271d824c14f39d4c1951b476b4617372d8bde0d3ec05`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 61.02 | **62.92** | 54.1 / 62.6 / 73.0 | +100.0 MW | -100.0 MW |
| **QLD1** | 49.83 | **52.43** | 44.9 / 51.8 / 61.9 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-3.04** | -11.2 / -3.5 / 6.3 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.01 | **13.23** | -2.9 / 10.6 / 37.9 | -100.0 MW | -17.6 MW |
| **VIC1** | 0.01 | **13.48** | 2.6 / 12.0 / 28.6 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3107` (`v3`: 825 · `v4`: 1516 · `v5`: 766)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,316,517.25` vs AEMO Baseline `A$1,085,617.79` (**+230,899.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,294,114.64` vs AEMO Baseline `A$1,063,118.38` (**+230,996.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$34,096.20` vs AEMO Baseline `A$39,246.64` (**-5,150.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,338,401.44` (`734.4 MWh`) vs AEMO Baseline `A$1,105,342.81` (`588.0 MWh`) (**+233,058.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.16 | 10.82 | -28.7% |
| QLD1 | 13.10 | 9.70 | -26.0% |
| SA1 | 35.91 | 30.34 | -15.5% |
| TAS1 | 15.26 | 11.87 | -22.2% |
| VIC1 | 16.30 | 12.57 | -22.9% |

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
