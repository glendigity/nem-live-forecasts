# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T12:10:00+11:00`
- **Published (Sydney):** `2026-12-20T12:02:52.310359+11:00` (**`+128s`** before interval start)
- **SHA-256 Digest:** `abc10b4cb5a30e0234090b693a1327e50a46a7a9d4aca0f3ef59d630cf91acad`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.48 | **51.45** | 44.1 / 51.2 / 59.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.31 | **45.06** | 38.4 / 44.7 / 52.7 | +0.0 MW | +0.0 MW |
| **SA1** | -7.01 | **-11.06** | -22.4 / -10.0 / -3.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -46.95 | **-23.37** | -52.9 / -23.1 / 6.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-29.07** | -49.1 / -29.4 / -7.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3055` (`v3`: 825 · `v4`: 1516 · `v5`: 714)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,518.52` vs AEMO Baseline `A$1,075,749.07` (**+227,769.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,582.57` vs AEMO Baseline `A$1,053,675.67` (**+227,906.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,733.14` vs AEMO Baseline `A$38,894.58` (**-5,161.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,515.63` (`320.9 MWh`) vs AEMO Baseline `A$1,089,620.00` (`345.8 MWh`) (**+228,895.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.33 | 10.90 | -28.9% |
| QLD1 | 13.23 | 9.80 | -25.9% |
| SA1 | 36.39 | 30.73 | -15.5% |
| TAS1 | 14.60 | 11.52 | -21.0% |
| VIC1 | 15.12 | 12.23 | -19.2% |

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
