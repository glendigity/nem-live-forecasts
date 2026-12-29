# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T00:40:00+11:00`
- **Published (Sydney):** `2026-12-30T00:32:31.963302+11:00` (**`+149s`** before interval start)
- **SHA-256 Digest:** `6b485d9e15eadd7447be4cb82093b15e76711820513d7a5ce243de3753ddc21d`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.69 | **101.78** | 94.3 / 101.8 / 109.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **106.79** | 99.1 / 106.4 / 115.5 | +0.0 MW | +0.0 MW |
| **SA1** | 66.30 | **36.54** | 16.2 / 38.0 / 53.2 | +0.0 MW | +100.0 MW |
| **TAS1** | 73.14 | **70.83** | 64.8 / 71.1 / 75.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-0.04** | -3.8 / -0.3 / 4.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5662` (`v3`: 825 · `v4`: 1516 · `v5`: 3321)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,199.04` vs AEMO Baseline `A$1,939,996.96` (**+395,202.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,601.24` vs AEMO Baseline `A$1,900,038.22` (**+392,563.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,048.25` vs AEMO Baseline `A$64,005.84` (**-7,957.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,333,559.17` (`318.2 MWh`) vs AEMO Baseline `A$1,951,322.80` (`330.6 MWh`) (**+382,236.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.21 | 9.30 | -23.8% |
| QLD1 | 10.82 | 8.11 | -25.0% |
| SA1 | 27.61 | 22.31 | -19.2% |
| TAS1 | 19.60 | 13.59 | -30.7% |
| VIC1 | 24.12 | 17.32 | -28.2% |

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
