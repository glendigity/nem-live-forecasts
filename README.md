# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T15:45:00+11:00`
- **Published (Sydney):** `2026-12-30T15:37:15.314347+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `71e2d95ed192678ddb4144257618b6b4d56d1636094782057e40c4a5315af174`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1545.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.98 | **87.02** | 69.9 / 85.0 / 110.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 56.13 | **83.43** | 63.0 / 80.1 / 114.2 | +0.0 MW | -100.0 MW |
| **SA1** | -14.97 | **-14.95** | -22.2 / -14.8 / -8.4 | +0.0 MW | -100.0 MW |
| **TAS1** | -21.36 | **-12.12** | -25.2 / -15.5 / 13.3 | -100.0 MW | +0.0 MW |
| **VIC1** | -19.99 | **-18.06** | -25.6 / -18.3 / -9.7 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5832` (`v3`: 825 · `v4`: 1516 · `v5`: 3491)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,319,084.62` vs AEMO Baseline `A$1,941,143.99` (**+377,940.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,275,878.22` vs AEMO Baseline `A$1,900,770.53` (**+375,107.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,107.56` vs AEMO Baseline `A$66,694.49` (**-8,586.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,340,270.99` (`489.2 MWh`) vs AEMO Baseline `A$1,958,480.39` (`355.9 MWh`) (**+381,790.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.02 | 9.25 | -23.0% |
| QLD1 | 10.73 | 8.04 | -25.1% |
| SA1 | 27.28 | 22.06 | -19.1% |
| TAS1 | 20.03 | 13.67 | -31.8% |
| VIC1 | 23.54 | 16.90 | -28.2% |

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
