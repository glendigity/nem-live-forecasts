# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T07:55:00+11:00`
- **Published (Sydney):** `2026-12-29T07:47:15.048378+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `e3f5b473e641375518dc8525421937a4f1410f3b4fd19fb47439e2361d0308d8`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **80.96** | 71.4 / 80.4 / 92.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 84.18 | **86.59** | 76.1 / 85.8 / 99.8 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-8.99** | -15.1 / -8.7 / -4.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.13 | **17.54** | -23.9 / 17.0 / 64.3 | +0.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **-0.55** | -4.8 / -0.6 / 3.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5475` (`v3`: 825 · `v4`: 1516 · `v5`: 3134)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,189,524.71` vs AEMO Baseline `A$1,815,224.68` (**+374,300.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,149,439.14` vs AEMO Baseline `A$1,777,600.76` (**+371,838.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,371.63` vs AEMO Baseline `A$59,648.54` (**-7,276.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,188,308.85` (`229.4 MWh`) vs AEMO Baseline `A$1,825,276.41` (`243.2 MWh`) (**+363,032.43**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.26 | 9.30 | -24.1% |
| QLD1 | 10.46 | 7.91 | -24.4% |
| SA1 | 27.74 | 22.41 | -19.2% |
| TAS1 | 18.77 | 13.02 | -30.6% |
| VIC1 | 21.99 | 15.85 | -27.9% |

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
