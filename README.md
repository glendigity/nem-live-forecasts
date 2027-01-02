# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-03T01:00:00+11:00`
- **Published (Sydney):** `2027-01-03T00:52:10.777655+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `76ff04b3c676931817aae6b1927c9bc0f52f139b5881d2a2a23de0006cda80a4`
- **DigiCert Timestamp Proof:** `receipts/20270103/seal-20270103-0100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **82.90** | 73.3 / 82.8 / 93.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 67.22 | **74.63** | 66.6 / 74.2 / 84.0 | +0.0 MW | +0.0 MW |
| **SA1** | 94.85 | **93.26** | 84.0 / 93.3 / 102.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.10 | **84.47** | 78.5 / 84.6 / 90.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 89.86 | **89.60** | 81.7 / 89.6 / 97.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6718` (`v3`: 825 · `v4`: 1516 · `v5`: 4377)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,644,311.17` vs AEMO Baseline `A$2,149,663.63` (**+494,647.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,594,428.50` vs AEMO Baseline `A$2,103,641.62` (**+490,786.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,914.02` vs AEMO Baseline `A$75,143.41` (**-9,229.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,463.63` (`739.0 MWh`) vs AEMO Baseline `A$2,205,573.80` (`833.0 MWh`) (**+475,889.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.89 | -22.5% |
| QLD1 | 10.49 | 7.82 | -25.4% |
| SA1 | 26.03 | 21.29 | -18.2% |
| TAS1 | 18.87 | 13.20 | -30.1% |
| VIC1 | 21.76 | 15.50 | -28.8% |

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
