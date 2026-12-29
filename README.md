# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T23:35:00+11:00`
- **Published (Sydney):** `2026-12-29T23:27:10.434925+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `52d6a62c1d93f0600411b13e8e4bd4e13c98572a96f02456a64ef57750d3eaa2`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-2335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 139.80 | **104.01** | 87.5 / 105.0 / 118.2 | +85.0 MW | +100.0 MW |
| **QLD1** | 139.50 | **124.53** | 106.3 / 124.5 / 142.9 | +0.0 MW | +0.0 MW |
| **SA1** | 40.01 | **36.31** | 26.8 / 37.0 / 43.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.13 | **66.00** | 54.5 / 67.1 / 73.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **1.73** | -2.7 / 1.4 / 7.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5644` (`v3`: 825 · `v4`: 1516 · `v5`: 3303)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,924.63` vs AEMO Baseline `A$1,936,152.46` (**+398,772.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,373.63` vs AEMO Baseline `A$1,896,246.64` (**+396,126.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,959.27` vs AEMO Baseline `A$63,901.98` (**-7,942.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,326,599.72` (`322.7 MWh`) vs AEMO Baseline `A$1,944,758.02` (`354.6 MWh`) (**+381,841.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.32 | -23.8% |
| QLD1 | 10.81 | 8.10 | -25.0% |
| SA1 | 27.68 | 22.35 | -19.2% |
| TAS1 | 19.63 | 13.60 | -30.7% |
| VIC1 | 24.19 | 17.37 | -28.2% |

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
