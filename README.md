# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T22:20:00+11:00`
- **Published (Sydney):** `2026-12-17T22:12:14.170396+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `68a963215d2315ccc1f6a8ddd948745c90b1ac2c83afe76d2b26675051f430c4`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 159.99 | **158.96** | 147.6 / 158.6 / 171.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 142.31 | **151.57** | 140.8 / 150.7 / 165.1 | +0.0 MW | +0.0 MW |
| **SA1** | 111.90 | **113.49** | 101.7 / 113.5 / 124.8 | +100.0 MW | +100.0 MW |
| **TAS1** | 83.47 | **80.99** | 72.8 / 81.5 / 87.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 35.96 | **30.01** | 17.4 / 29.9 / 43.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2340` (`v3`: 825 · `v4`: 1515)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,161,850.31` vs AEMO Baseline `A$921,135.73` (**+240,714.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,144,446.94` vs AEMO Baseline `A$903,423.82` (**+241,023.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,033.54` vs AEMO Baseline `A$33,830.19` (**-4,796.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,145,439.37` (`340.6 MWh`) vs AEMO Baseline `A$947,862.35` (`584.6 MWh`) (**+197,577.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.43 | -31.5% |
| QLD1 | 14.73 | 10.74 | -27.1% |
| SA1 | 44.73 | 37.68 | -15.8% |
| TAS1 | 15.83 | 12.21 | -22.9% |
| VIC1 | 16.01 | 12.85 | -19.7% |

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
