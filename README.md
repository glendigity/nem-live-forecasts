# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T21:05:00+11:00`
- **Published (Sydney):** `2026-12-23T20:57:11.760040+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `cfd5e10d387b76cd4726eb8270edefd9d6a5c8403e02aa58d712e73b96eafba5`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-2105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 81.56 | **78.78** | 71.5 / 78.8 / 86.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.81 | **93.99** | 85.5 / 93.2 / 104.9 | +0.0 MW | +0.0 MW |
| **SA1** | 23.50 | **22.16** | 16.9 / 22.2 / 27.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.14 | **-1.29** | -25.1 / -3.4 / 32.1 | +100.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **-1.44** | -5.4 / -1.4 / 2.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3987` (`v3`: 825 · `v4`: 1516 · `v5`: 1646)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,021.19` vs AEMO Baseline `A$1,537,465.88` (**+294,555.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,801,821.40` vs AEMO Baseline `A$1,507,542.27` (**+294,279.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,888.96` vs AEMO Baseline `A$50,982.37` (**-6,093.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,093.64` (`756.4 MWh`) vs AEMO Baseline `A$1,565,947.91` (`694.7 MWh`) (**+290,145.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.72 | 10.08 | -26.6% |
| QLD1 | 11.77 | 8.75 | -25.6% |
| SA1 | 33.72 | 27.81 | -17.5% |
| TAS1 | 18.24 | 13.85 | -24.1% |
| VIC1 | 26.29 | 18.83 | -28.4% |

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
