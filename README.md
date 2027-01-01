# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T23:10:00+11:00`
- **Published (Sydney):** `2027-01-01T23:02:15.003869+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `068dd5a3d44c9bebf4a087641d134d41806ccbc5d698564ab921159c776e8775`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-2310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 73.14 | **70.82** | 64.2 / 70.9 / 77.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.02 | **72.29** | 65.7 / 71.9 / 80.2 | +0.0 MW | +0.0 MW |
| **SA1** | 72.44 | **71.80** | 64.6 / 71.7 / 79.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 78.19 | **77.11** | 70.6 / 77.2 / 83.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 77.41 | **75.33** | 68.4 / 75.4 / 82.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6438` (`v3`: 825 · `v4`: 1516 · `v5`: 4097)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,557,136.76` vs AEMO Baseline `A$2,098,681.58` (**+458,455.18**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,509,091.94` vs AEMO Baseline `A$2,054,078.25` (**+455,013.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,856.03` vs AEMO Baseline `A$72,664.30` (**-8,808.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,596,851.54` (`813.8 MWh`) vs AEMO Baseline `A$2,152,168.88` (`834.3 MWh`) (**+444,682.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.69 | 9.04 | -22.6% |
| QLD1 | 10.71 | 7.99 | -25.4% |
| SA1 | 26.42 | 21.37 | -19.1% |
| TAS1 | 19.20 | 13.42 | -30.1% |
| VIC1 | 22.35 | 15.94 | -28.7% |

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
