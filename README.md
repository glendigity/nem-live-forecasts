# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T23:40:00+11:00`
- **Published (Sydney):** `2027-01-01T23:32:13.221743+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `e44f765d0537ca01f637f1c3b9dd90c4579cf2668a387302fbbfa20ce4298ce3`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-2340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.95 | **75.14** | 67.1 / 75.3 / 83.0 | +100.0 MW | +100.0 MW |
| **QLD1** | 74.01 | **74.94** | 67.3 / 74.8 / 83.2 | +100.0 MW | +100.0 MW |
| **SA1** | 75.19 | **75.82** | 67.3 / 75.5 / 85.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 83.24 | **83.43** | 75.4 / 83.3 / 92.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **81.11** | 72.7 / 80.9 / 90.3 | +0.0 MW | +0.0 MW |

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
