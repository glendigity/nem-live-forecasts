# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T17:55:00+11:00`
- **Published (Sydney):** `2026-12-21T17:47:10.023164+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `47570e733c23f38c0ffc16784283e554078f68f7a124d6e8ba6ac86d2c469f7e`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.51 | **104.11** | 93.6 / 104.4 / 114.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.58 | **90.86** | 83.0 / 90.3 / 100.5 | +0.0 MW | +0.0 MW |
| **SA1** | 129.00 | **188.68** | 133.7 / 180.8 / 268.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 125.19 | **187.65** | 135.9 / 185.5 / 247.1 | +100.0 MW | -100.0 MW |
| **VIC1** | 139.95 | **245.11** | 167.4 / 240.5 / 333.7 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3400` (`v3`: 825 · `v4`: 1516 · `v5`: 1059)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,358,428.59` vs AEMO Baseline `A$1,096,399.94` (**+262,028.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,333,757.50` vs AEMO Baseline `A$1,071,926.35` (**+261,831.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,426.11` vs AEMO Baseline `A$44,247.92` (**-5,821.82**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,418,587.61` (`880.7 MWh`) vs AEMO Baseline `A$1,146,161.15` (`768.1 MWh`) (**+272,426.45**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.71 | 10.63 | -27.7% |
| QLD1 | 12.76 | 9.40 | -26.3% |
| SA1 | 34.64 | 28.63 | -17.4% |
| TAS1 | 14.98 | 11.59 | -22.7% |
| VIC1 | 15.90 | 12.23 | -23.1% |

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
