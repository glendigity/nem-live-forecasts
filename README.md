# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T15:30:00+11:00`
- **Published (Sydney):** `2026-12-26T15:23:28.072488+11:00` (**`+92s`** before interval start)
- **SHA-256 Digest:** `376cb85ac9f39dc2164afc03ca4d29b69b4ab23520ca83ddbc1f1e778e3810fb`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1530.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -8.34 | **-6.42** | -10.5 / -7.0 / -0.4 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.70 | **-9.80** | -14.5 / -9.7 / -5.3 | -100.0 MW | -100.0 MW |
| **SA1** | -7.52 | **-9.52** | -15.8 / -9.1 / -4.8 | +0.0 MW | -100.0 MW |
| **TAS1** | 40.10 | **-8.99** | -25.8 / -10.5 / 13.2 | +0.0 MW | +100.0 MW |
| **VIC1** | -8.01 | **-8.45** | -13.0 / -8.5 / -3.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4736` (`v3`: 825 · `v4`: 1516 · `v5`: 2395)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,934,111.91` vs AEMO Baseline `A$1,613,114.16` (**+320,997.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,900,044.60` vs AEMO Baseline `A$1,580,317.59` (**+319,727.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,539.03` vs AEMO Baseline `A$54,719.44` (**-6,180.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,948,583.63` (`526.5 MWh`) vs AEMO Baseline `A$1,635,037.03` (`485.7 MWh`) (**+313,546.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.83 | 9.60 | -25.2% |
| QLD1 | 10.84 | 8.10 | -25.3% |
| SA1 | 29.43 | 24.43 | -17.0% |
| TAS1 | 19.62 | 13.54 | -31.0% |
| VIC1 | 23.79 | 17.07 | -28.3% |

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
